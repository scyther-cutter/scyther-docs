# scyther-notification Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Serviço Bun que consome `evt.video.failed`/`evt.video.completed` do RabbitMQ e envia e-mail por SMTP, sem perder nem duplicar notificação.

**Architecture:** Hexagonal leve como o worker: `domain` (decodificação e e-mails, puro), `app` (caso de uso com portas), `adapters` (amqp, redis, smtp, http), `observability`, `main.ts` compõe. Retry pelas filas de espera do chart, contando tentativas no header `x-notification-attempt`.

**Tech Stack:** Bun 1.3, TypeScript, amqplib, nodemailer, cliente Redis nativo do Bun (`RedisClient`), zod 4, prom-client, OpenTelemetry (sdk-trace-node + OTLP proto), pino, Ajv 2020 + ajv-formats (testes), testcontainers (integração), oxlint/oxfmt.

**Spec:** `scyther-docs/docs/superpowers/specs/2026-12-06-scyther-notification-design.md`

## Global Constraints

- Repo `scyther-cutter/scyther-notification`, privado, local em `~/codes/faculdade/pos/scyther/scyther-notification`.
- Nenhuma dependência de pacotes do Bunzina (`@lucas-pmelo/*`).
- Fila padrão `scyther-notification.inbox`; retry em `<fila>.retry.5s` (tentativa 2) e `<fila>.retry.30s` (tentativa 3); depois `<fila>.dlq`. Republicação pela exchange `""` com publisher confirms.
- Header de tentativa: `x-notification-attempt` (ausente = 1). O corpo é republicado byte a byte.
- Chave de idempotência: `notification:{messageId}`, `SET NX EX` com `IDEMPOTENCY_TTL_SECONDS` (padrão 604800).
- Decodificação em runtime ignora campos desconhecidos; `errorCode` desconhecido usa texto genérico.
- Cobertura ≥ 80% em linhas, funções e statements no `bunfig.ci.toml`.
- Textos de e-mail, logs e mensagens de erro em pt-BR.
- Commits em português no padrão `feat:`/`chore:`/`test:`/`docs:`.

## Review Focus

- `originalFilename` com `<script>`/aspas → aparece escapado no HTML (teste na Task 2).
- `errorCode` fora do enum atual → e-mail genérico, não DLQ (Task 2).
- Evento com `attempt: 3` do worker → ainda tem 3 tentativas de envio (Task 4).
- Redis fora do ar → `nack` com requeue, nenhum e-mail enviado (Tasks 3 e 4).
- Confirm da republicação falha → `nack` com requeue da original, não `ack` (Task 4).

---

### Task 1: Esqueleto do repositório e configuração

**Files:**
- Create: `package.json`, `tsconfig.json`, `bunfig.toml`, `bunfig.ci.toml`, `.oxlintrc.json`, `.oxfmtrc.json`, `.gitignore`, `.dockerignore`, `Makefile`, `contracts/` (cópia de `scyther-docs/docs/contracts` sem README), `src/config.ts`
- Test: `src/config.test.ts`

**Interfaces:**
- Produces: `loadConfig(env: Record<string, string | undefined>): Config` com `Config = { amqpUrl, amqpQueue, amqpPrefetch, redisUrl, idempotencyTtlSeconds, smtp: { host, port, secure, user?, password? }, mailFrom, webBaseUrl, httpPort, shutdownTimeoutMs, logLevel, otlpEndpoint? }`. Lança `Error` listando as variáveis inválidas.
- Makefile: `test`, `test-all`, `cover` (usa `bunfig.ci.toml`), `lint`, `sync-contracts`, `check-contracts` (iguais aos do worker, `DOCS ?= ../scyther-docs`).

- [ ] **Step 1:** `git init`, criar arquivos de projeto e `bun add`/`bun add -d` das libs do Tech Stack.
- [ ] **Step 2: Testes de config:** defaults (`amqpQueue === 'scyther-notification.inbox'`, `amqpPrefetch === 10`, `idempotencyTtlSeconds === 604800`, `httpPort === 8080`, `shutdownTimeoutMs === 30000`, `smtp.secure === false`); `AMQP_URL`, `REDIS_URL`, `SMTP_HOST`, `MAIL_FROM`, `WEB_BASE_URL` obrigatórias (erro cita o nome); `SMTP_PORT=abc` falha; `WEB_BASE_URL` sem barra final normalizada.
- [ ] **Step 3:** Rodar `bun test src/config.test.ts` → FAIL.
- [ ] **Step 4:** Implementar `loadConfig` com zod.
- [ ] **Step 5:** `bun test` → PASS; `make check-contracts` → sem diff.
- [ ] **Step 6:** Commit `chore: esqueleto do scyther-notification`.

### Task 2: Domínio — decodificação dos eventos e e-mails

**Files:**
- Create: `src/domain/events.ts`, `src/domain/emails.ts`, `src/domain/html.ts`
- Test: `src/domain/events.test.ts`, `src/domain/emails.test.ts`, `test/contract.test.ts`

**Interfaces:**
- Produces:
  - `type CompletedEvent = { messageId; type: 'evt.video.completed'; occurredAt; correlationId; attempt; payload: { videoId; userId; userEmail; originalFilename; frameCount; zipKey; zipSizeBytes; thumbnailKey; durationSeconds } }`
  - `type FailedEvent = { ...; type: 'evt.video.failed'; payload: { videoId; userId; userEmail; originalFilename; errorCode: string; errorMessage: string } }`
  - `type VideoEvent = CompletedEvent | FailedEvent`
  - `class InvalidMessageError extends Error`
  - `decodeEvent(body: string | Uint8Array): VideoEvent` — JSON inválido, tipo não tratado ou campo obrigatório ausente → `InvalidMessageError`. Campos extras são aceitos (zod `looseObject`/strip).
  - `type Email = { to: string; subject: string; html: string; text: string }`
  - `renderEmail(event: VideoEvent, webBaseUrl: string): Email`
  - `escapeHtml(s: string): string`

- [ ] **Step 1: Testes:**
  - `decodeEvent` aceita os dois `contracts/examples/evt.video.*.json`; aceita com campo extra no payload; rejeita `cmd.video.process`, JSON quebrado e `userEmail` ausente.
  - Falha: `subject === 'Não conseguimos processar corrompido.mp4'`, `to === payload.userEmail`; `INVALID_MEDIA` gera texto contendo "não é um vídeo válido"; `FFMPEG_ERROR`/`STORAGE_ERROR` sugerem tentar de novo; `errorCode: 'NOVO_CODIGO'` gera texto genérico e inclui o `errorMessage`.
  - Conclusão: `subject === 'Seus frames de aula1.mp4 estão prontos'`; HTML contém `https://app.test/videos/3f6c1e2a-...` (para `webBaseUrl='https://app.test'`), "312 frames", tamanho do zip legível ("48 MB"), duração ("5 min 12 s").
  - `originalFilename = '<script>"x"</script>.mp4'` → HTML não contém `<script>`, contém `&lt;script&gt;`.
  - `test/contract.test.ts`: cada arquivo de `contracts/examples/` passa no seu schema via Ajv 2020 (com `$ref` relativos) e os exemplos `evt.video.*` passam por `decodeEvent` + `renderEmail`.
- [ ] **Step 2:** Rodar → FAIL.
- [ ] **Step 3:** Implementar. Textos por código de erro em um `Record<string, { titulo; explicacao; podeTentarDeNovo }>` em `emails.ts`. HTML com estilos inline, mesma estrutura para os dois e-mails.
- [ ] **Step 4:** Rodar → PASS.
- [ ] **Step 5:** Commit `feat: decodificação dos eventos e templates de e-mail`.

### Task 3: Caso de uso NotifyVideoOutcome

**Files:**
- Create: `src/app/ports.ts`, `src/app/notify-video-outcome.ts`
- Test: `src/app/notify-video-outcome.test.ts`

**Interfaces:**
- Consumes: `VideoEvent`, `Email`, `renderEmail` (Task 2).
- Produces:
  - `interface IdempotencyStore { claim(messageId: string): Promise<boolean>; release(messageId: string): Promise<void> }`
  - `interface Mailer { send(email: Email): Promise<void> }`
  - `class SendFailedError extends Error` (com `cause`)
  - `class NotifyVideoOutcome { constructor(deps: { store; mailer; webBaseUrl }); execute(event: VideoEvent): Promise<'sent' | 'duplicate'> }`

- [ ] **Step 1: Testes com fakes:** claim true → envia um e-mail e retorna `'sent'`; claim false → não envia, `'duplicate'`; mailer lança → `release` chamado com o `messageId` e lança `SendFailedError`; `claim` lança → erro propaga como está (não é `SendFailedError`) e nada é enviado.
- [ ] **Step 2:** Rodar → FAIL. **Step 3:** Implementar. **Step 4:** Rodar → PASS.
- [ ] **Step 5:** Commit `feat: caso de uso de notificação com idempotência`.

### Task 4: Consumidor AMQP (ack, retry, DLQ, requeue)

**Files:**
- Create: `src/adapters/amqp/retry.ts`, `src/adapters/amqp/consumer.ts`, `src/adapters/amqp/connection.ts`
- Test: `src/adapters/amqp/retry.test.ts`, `src/adapters/amqp/consumer.test.ts`

**Interfaces:**
- Consumes: `decodeEvent`, `InvalidMessageError`, `NotifyVideoOutcome`, `SendFailedError`.
- Produces:
  - `ATTEMPT_HEADER = 'x-notification-attempt'`
  - `readAttempt(headers?: Record<string, unknown>): number` (ausente/inválido → 1)
  - `nextDestination(queue: string, attempt: number): { queue: string; attempt: number }` → 1→`.retry.5s`/2, 2→`.retry.30s`/3, ≥3→`.dlq`/attempt
  - `type ConsumerChannel` — subconjunto de `amqplib.Channel` usado (`consume`, `ack`, `nack`, `cancel`, `prefetch`); `type Republisher = (queue: string, msg: ConsumeMessage, attempt: number) => Promise<void>` (publica no `ConfirmChannel` com exchange `""` e espera confirm; copia `content`, `messageId`, `type`, `correlationId`, `contentType`, `deliveryMode: 2` e headers, sobrescrevendo `x-notification-attempt`)
  - `class Consumer { constructor(deps: { channel; republish; queue; useCase; log; metrics }); start(): Promise<void>; stop(timeoutMs: number): Promise<void>; isConsuming(): boolean }`
  - `connectAmqp(url: string): Promise<{ connection; channel: Channel; confirmChannel: ConfirmChannel }>`

- [ ] **Step 1: Testes de `retry.ts`:** tabela de `nextDestination`, `readAttempt` com número, string `"2"`, ausente.
- [ ] **Step 2: Testes do consumidor** (canal falso registrando ack/nack; `republish` falso):
  - sucesso → `ack`; duplicata → `ack`.
  - corpo inválido → `nack(msg, false, false)`.
  - `SendFailedError` sem header → `republish('scyther-notification.inbox.retry.5s', msg, 2)` e depois `ack`.
  - com header 2 → `.retry.30s`/3; com header 3 → `.dlq` e `ack`.
  - envelope com `attempt: 3` e sem header → vai para `.retry.5s` (o `attempt` do worker é ignorado).
  - `republish` rejeita → `nack(msg, false, true)`, sem `ack`.
  - erro que não é `SendFailedError` (Redis) → `nack(msg, false, true)`.
  - `traceparent` no header vira contexto pai do span (verificar com `trace.getSpanContext` dentro de um useCase falso).
  - `stop()` chama `cancel(consumerTag)` e espera os handlers em curso; `isConsuming()` vira false.
- [ ] **Step 3:** Rodar → FAIL. **Step 4:** Implementar (span `consume <type>` kind CONSUMER, `propagation.extract` dos headers; métricas por resultado). **Step 5:** Rodar → PASS.
- [ ] **Step 6:** Commit `feat: consumidor AMQP com retry por filas de espera e DLQ`.

### Task 5: Adapters Redis, SMTP, HTTP e observabilidade

**Files:**
- Create: `src/adapters/redis/idempotency-store.ts`, `src/adapters/smtp/mailer.ts`, `src/adapters/http/server.ts`, `src/observability/{logger,metrics,tracing}.ts`
- Test: `src/adapters/http/server.test.ts`, `src/adapters/smtp/mailer.test.ts`, `src/observability/metrics.test.ts` (Redis e SMTP reais ficam na Task 7)

**Interfaces:**
- Produces:
  - `class RedisIdempotencyStore implements IdempotencyStore { constructor(client: RedisClient, ttlSeconds: number) }` — `SET notification:{id} 1 NX EX ttl` via `client.send`, `DEL` no release.
  - `class SmtpMailer implements Mailer { constructor(transport: Transporter, from: string) }`; `createTransport(cfg.smtp)`.
  - `type Metrics = { messages: Counter<'type'|'result'>; sendDuration: Histogram<'type'>; registry: Registry }`; `createMetrics(): Metrics` com os nomes do spec §5.6.
  - `startHttpServer({ port, ready: () => boolean, registry }): { stop(): void; port: number }` — `/healthz` 200, `/readyz` 200/503, `/metrics` texto Prometheus, outros 404.
  - `createLogger(level)` (pino, campo `traceId`/`spanId` do span ativo via mixin); `startTracing(serviceName, otlpEndpoint?)` → `{ shutdown(): Promise<void> }`.
- [ ] **Step 1: Testes:** servidor na porta 0 — `/readyz` 503 quando `ready()` false e 200 quando true, `/metrics` contém `scyther_notification_messages_total`; mailer com transport falso recebe `{ from, to, subject, html, text }`.
- [ ] **Step 2:** FAIL → implementar → PASS.
- [ ] **Step 3:** Commit `feat: adapters de Redis, SMTP, HTTP e observabilidade`.

### Task 6: Composição, shutdown, imagem e compose

**Files:**
- Create: `src/main.ts`, `Dockerfile`, `compose.yaml`
- Test: verificação manual descrita abaixo (a integração da Task 7 cobre o caminho)

**Interfaces:**
- Consumes: tudo acima. `compose.yaml` inclui `../scyther-chart/compose.yaml` e define o serviço `notification` (porta `${NOTIFICATION_HTTP_PORT:-8082}:8080`, depende de rabbitmq/redis healthy e mailpit).

- [ ] **Step 1:** `main.ts`: `loadConfig(process.env)` → tracing → logger → Redis → AMQP (`prefetch`) → consumer → HTTP. SIGTERM/SIGINT: `consumer.stop(shutdownTimeoutMs)`, fechar canais, conexão, Redis, HTTP, tracing; sai 0. Erro/close da conexão AMQP → log e sai 1.
- [ ] **Step 2:** Dockerfile multi-stage (`oven/bun:1.3` instala deps de produção; runtime `oven/bun:1.3-slim`, `USER bun`, `CMD ["bun","run","src/main.ts"]`).
- [ ] **Step 3:** `docker compose up -d --build`, publicar o exemplo `evt.video.failed` pela API HTTP do RabbitMQ (`/api/exchanges/%2F/scyther.events/publish`) e conferir no Mailpit (`GET localhost:8025/api/v1/messages`) que chegou um e-mail com o assunto esperado; `curl localhost:8082/readyz` → 200.
- [ ] **Step 4:** Commit `feat: composição do serviço, Dockerfile e compose local`.

### Task 7: Testes de integração

**Files:**
- Create: `test/integration/notification.test.ts`, `test/integration/containers.ts`

**Interfaces:**
- `containers.ts`: `startStack(): Promise<{ amqpUrl; redisUrl; smtpHost; smtpPort; mailpitApi; stop() }>` com RabbitMQ `4-management` carregando `../scyther-chart/local/rabbitmq/definitions.json` (copiado para `test/fixtures/` pelo Makefile), Redis 7.4 e Mailpit v1.34. Pulado se `INTEGRATION` não estiver definido (`make test-all` define).

- [ ] **Step 1: Testes:** evento `failed` publicado em `scyther.events` → exatamente 1 e-mail no Mailpit para `userEmail`; mesma mensagem publicada duas vezes → 1 e-mail; SMTP apontando para porta fechada → mensagem chega em `scyther-notification.inbox.dlq` depois de passar pelas duas filas de espera (teste com timeout de 60 s).
- [ ] **Step 2:** `make test-all` → PASS.
- [ ] **Step 3:** Commit `test: integração com RabbitMQ, Redis e Mailpit`.

### Task 8: CI, README, publicação e adendo na documentação

**Files:**
- Create: `.github/workflows/ci.yml`, `README.md`
- Modify (scyther-docs): `docs/adr/0005-...md` (consequência sobre o `attempt`), `docs/contracts/README.md` (seção Envelope: o `attempt` é do worker; cada consumidor conta as próprias tentativas), `README.md` (link do design)

- [ ] **Step 1:** CI em PR e push na `main`: `bun install --frozen-lockfile`, `oxlint`, `oxfmt --check`, `bun test --config=./bunfig.ci.toml` (gate 80%), build da imagem. O `check-contracts` precisa do scyther-docs: fazer checkout de `scyther-cutter/scyther-docs` com `secrets.DOCS_TOKEN` se existir, senão pular com aviso.
- [ ] **Step 2:** README: o que faz, fluxo, retry, variáveis de ambiente, como rodar e testar.
- [ ] **Step 3:** `make lint && make cover` → PASS.
- [ ] **Step 4:** `gh repo create scyther-cutter/scyther-notification --private --source . --push` (commit inicial já feito nas tasks).
- [ ] **Step 5:** No scyther-docs, branch `docs/notification`, commitar spec, plano e adendos.
