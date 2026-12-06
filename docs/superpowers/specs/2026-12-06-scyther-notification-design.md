# scyther-notification — Design

- Data: 2026-12-06
- Status: implementado em `scyther-cutter/scyther-notification` (detalhes marcados como decisão do Claude)
- Design-mãe: [2026-11-18-scyther-hackathon-design.md](2026-11-18-scyther-hackathon-design.md) §5.8

## 1. Intenção

O enunciado exige avisar o usuário quando o processamento de um vídeo falha. O
`scyther-notification` é o serviço que faz isso: consome os eventos finais do worker e manda
e-mail. Ele também avisa da conclusão (extra), para o usuário não precisar ficar olhando a lista.

Ele fecha o ciclo da mensageria que o worker abriu (worker → `scyther.events` → e-mail) e serve de
primeiro consumidor Bun dos contratos, cujo padrão (retry, idempotência, teste de contrato) a API
reaproveita depois no inbox dela.

## 2. Objetivos, não-objetivos, anti-objetivos

**Objetivos**

- Consumir `evt.video.failed` e `evt.video.completed` da fila do notifier.
- Enviar um e-mail HTML (pt-BR) por evento, por SMTP: Mailpit no local e no cluster, SMTP real só
  por configuração (ADR 0014).
- Nunca perder notificação: ack manual só depois do envio; falha de SMTP passa pelas filas de
  espera `.retry.5s` e `.retry.30s`; depois de 3 tentativas, DLQ.
- Nunca mandar o mesmo e-mail duas vezes pela mesma mensagem (ADR 0006): `SET NX` no Redis por
  `messageId`.
- Trace contínuo worker (Go) → notification (Bun), via `traceparent` no header AMQP.
- Operável: `/healthz`, `/readyz`, `/metrics`, logs JSON com `traceId`, graceful shutdown.

**Não-objetivos**

- Outros canais (SMS, push, webhook). O design não fecha a porta, mas não constrói.
- Preferências de notificação por usuário (não há banco).
- Chart Helm e workflow de deploy no EKS: entram no passo 4 do design-mãe, junto dos outros
  serviços.

**Anti-objetivos (falharia mesmo funcionando)**

- E-mail perdido porque o SMTP piscou e a mensagem foi descartada.
- E-mail duplicado a cada redelivery.
- Consultar a API ou um banco para montar o e-mail (quebra a ADR 0002).
- Rejeitar mensagem por campo desconhecido em tempo de execução (quebra as regras de evolução
  dos contratos).

## 3. Restrições

- Projeto independente do Bunzina: nada de copiar o repositório-template nem depender de pacotes
  da Fase 4 (`@lucas-pmelo/logger`). Padrões podem ser reaproveitados.
- Repositório `scyther-cutter/scyther-notification`, privado como os demais por enquanto.
- Stack Bun (ADR 0001). Cobertura ≥ 80% no CI (§5.13 do design-mãe).
- Os contratos em `scyther-docs/docs/contracts/` são a fonte da verdade. O repo guarda uma cópia
  sincronizada (`make sync-contracts` / `check-contracts`), como o worker.
- Topologia já existe no `scyther-chart/local/rabbitmq/definitions.json`: fila
  `scyther-notification.inbox`, ligada a `evt.video.completed` e `evt.video.failed`, com
  `.retry.5s`, `.retry.30s` e `.dlq`.

## 4. Abordagens consideradas

1. **Partir do `bunzina-billing` (template da Fase 4)** — rápido, mas traz Postgres, migrations e
   dependências do Bunzina; o Lucas quer o Scyther apartado. Descartada.
2. **Serviço enxuto do zero, Bun puro (escolhida)** — `Bun.serve` para health/métricas, cliente
   Redis nativo do Bun, `amqplib`, `nodemailer`. Poucas dependências, cada uma com motivo.
3. **Elysia como na API** — dá OpenAPI e validação, mas o notifier só expõe três rotas de
   operação. Peso sem ganho.

## 5. Design

### 5.1 Estrutura (hexagonal leve, como o worker)

```
src/
  domain/        notificação: tipos dos eventos, montagem do e-mail (assunto, corpo), códigos de erro → texto
  app/           caso de uso NotifyVideoOutcome (idempotência + render + envio), portas
  adapters/
    amqp/        conexão, consumidor (ack/retry/DLQ), decodificação do envelope
    redis/       IdempotencyStore (SET NX / DEL)
    smtp/        Mailer (nodemailer)
    http/        /healthz, /readyz, /metrics
  observability/ tracing OTel, métricas prom-client, logger
  config.ts      env validado com zod
  main.ts        composição e shutdown
contracts/       cópia dos schemas e exemplos do scyther-docs
test/            integração (Testcontainers)
```

### 5.2 Fluxo de uma mensagem

1. Decodifica o corpo com zod (lenient: ignora campos desconhecidos). Corpo inválido ou tipo
   desconhecido → `nack` sem requeue → DLQ (erro inesperado, gera alerta).
2. Extrai o `traceparent` dos headers e abre um span `CONSUMER`.
3. Reserva em dois estados: `SET notification:{messageId} pending NX EX 120`. Se a chave existe e
   vale `sent` → `ack` (duplicata). Se vale `pending` → envio em curso: espera com backoff e tenta
   de novo.
4. Renderiza (antes da reserva: erro de template é bug, não falha de SMTP) e envia o e-mail.
5. Sucesso → `SET ... sent EX <TTL>` e `ack`. Falha de envio → `DEL` da chave e agenda retry
   (5.3). Redis com erro ou confirm da republicação falhando → segura a mensagem e tenta de novo
   com backoff (1 s → 10 s), sem `nack`, para não gastar o `x-delivery-limit` em loop; no
   desligamento, `nack` com requeue. Se o Redis desiste de reconectar, a conexão AMQP cai ou o
   broker cancela o consumidor → o processo sai com código 1.

Processo morto durante o envio: a reserva `pending` expira e a redelivery envia. Duplicata só
acontece se o processo morrer entre o envio e a marcação `sent` (revisão final, achados C1/I1).

### 5.3 Retry (decisão do Claude)

O `attempt` do envelope conta as tentativas de **processamento do worker** (1 a 3). Usá-lo para
os retries de e-mail deixaria um `failed` com `attempt = 3` sem nenhuma tentativa de envio. Por
isso o notifier conta as próprias tentativas no header AMQP `x-notification-attempt` e republica
o **corpo intacto** (mesmo `messageId`, o que mantém a idempotência):

| Tentativa de envio | Falhou → |
|---|---|
| 1 (sem header) | publica na fila `<fila>.retry.5s` com header = 2 |
| 2 | `<fila>.retry.30s` com header = 3 |
| 3 | `<fila>.dlq` |

A republicação vai pela exchange padrão `""` com publisher confirms, e o `ack` da original só
acontece depois do confirm (se o confirm falhar → `nack` com requeue), igual ao worker.
Isso pede um adendo à ADR 0005/README dos contratos dizendo que o `attempt` do envelope é do
worker e que cada consumidor conta as próprias tentativas.

### 5.4 E-mails

- **Falha:** assunto "Não conseguimos processar {originalFilename}", explica o erro em linguagem
  do usuário a partir do `errorCode` (tabela no domínio, com o `errorMessage` do evento como
  detalhe), e diz o que fazer (enviar outro arquivo, ou tentar de novo para erros recuperáveis).
- **Conclusão:** assunto "Seus frames de {originalFilename} estão prontos", com quantidade de
  frames, duração e tamanho do zip, e botão para `{WEB_BASE_URL}/videos/{videoId}`. O link é para
  o front, porque o download exige JWT (decisão do Claude).
- HTML com estilos inline + versão texto. Templates em TypeScript (funções puras com escape de
  HTML), sem engine de template. O nome do arquivo vem do usuário: sempre escapado.

### 5.5 Configuração (env)

`AMQP_URL`, `AMQP_QUEUE` (padrão `scyther-notification.inbox`), `AMQP_PREFETCH` (10), `REDIS_URL`,
`IDEMPOTENCY_TTL_SECONDS` (7 dias), `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`,
`SMTP_PASSWORD`, `MAIL_FROM`, `WEB_BASE_URL`, `HTTP_PORT` (8080), `SHUTDOWN_TIMEOUT_SECONDS`,
`LOG_LEVEL`, `OTEL_EXPORTER_OTLP_ENDPOINT` (opcional; sem ele o tracing roda sem exportar).

### 5.6 Operação

- `/healthz`: processo vivo. `/readyz`: conectado ao RabbitMQ e ao Redis e consumindo.
- Métricas: `scyther_notification_messages_total{type,result}` (`sent`, `duplicate`, `retry`,
  `dead_letter`, `invalid`), `scyther_notification_send_duration_seconds{type}`.
- SIGTERM: cancela o consumo, espera os envios em curso até o timeout, fecha canal e conexões.
  Mensagens não confirmadas voltam para a fila sozinhas.
- Queda da conexão AMQP: o processo encerra com erro e o orquestrador reinicia (simples e
  previsível; mesmo comportamento do worker).

### 5.7 Testes

- **Unitários** (`bun test`): templates (escape, textos por código de erro), caso de uso com
  fakes, decisões do consumidor (ack/retry/DLQ/requeue) com canal falso, config.
- **Contrato**: os `contracts/examples/` passam no schema (Ajv 2020 + ajv-formats) e são tratados
  pelo handler real; o `check-contracts` falha se a cópia divergir do `scyther-docs`.
- **Integração** (Testcontainers): RabbitMQ com o `definitions.json` do chart, Redis e Mailpit.
  Publica um evento → e-mail aparece na API do Mailpit; mesma mensagem duas vezes → um e-mail;
  SMTP fora → mensagem passa pelo retry e cai na DLQ.
- Gate de cobertura 80% no `bunfig` de CI; lint e formato com oxlint/oxfmt.

### 5.8 Entrega

- Repo com README, Dockerfile multi-stage (usuário não-root), `compose.yaml` que inclui o do
  `scyther-chart` (como o worker), Makefile, workflow de CI (lint, testes com cobertura,
  check de contratos, build da imagem).
- Fora deste repo: adendo na ADR 0005 e no README dos contratos sobre o `attempt` (5.3).

## 6. Deixado para quem constrói

- Texto exato dos e-mails e visual dos templates.
- Nomes finais de métricas além das listadas.
- Se o CI roda a integração (Testcontainers no runner do GitHub funciona; decidir pelo tempo).
