# Modelo de ameaças (STRIDE)

Parte do [C4 de contêineres](../diagramas/c4.md) e das medidas da §5.16 do
[design](../superpowers/specs/2026-11-18-scyther-hackathon-design.md). Cada medida aqui responde a
uma ameaça identificada; o que não tem mitigação aparece como risco aceito.

## Fluxo de dados e fronteiras de confiança

```mermaid
flowchart LR
    subgraph internet["Internet (não confiável)"]
        browser["Navegador"]
    end

    subgraph aws["AWS (conta do Academy)"]
        s3[("S3 privado<br/>uploads/ outputs/")]
        rds[("RDS PostgreSQL")]
        subgraph cluster["Cluster EKS (rede interna)"]
            ingress["Ingress"]
            web["scyther-web<br/>(proxy /api)"]
            api["scyther-api"]
            rabbit[["RabbitMQ"]]
            redis[("Redis")]
            worker["scyther-worker"]
            notif["scyther-notification"]
        end
    end

    smtp["Servidor SMTP"]

    browser -- "JWT em cookie HttpOnly" --> ingress --> web --> api
    browser -- "PUT/GET por URL pré-assinada" --> s3
    api -- "SQL (só a API)" --> rds
    api -- "presign, HEAD, multipart" --> s3
    api -- "outbox → cmd.video.process" --> rabbit
    rabbit -- "cmd.video.process" --> worker
    worker -- "evt.video.*" --> rabbit
    rabbit -- "evt.video.*" --> api
    rabbit -- "evt.video.completed/failed" --> notif
    worker -- "GET original, PUT zip/miniatura" --> s3
    worker -- "progresso" --> redis
    api -- "SSE ← pub/sub, rate limit" --> redis
    notif -- "idempotência" --> redis
    notif -- "SMTP" --> smtp
```

Fronteiras:

1. **Internet → ingress**: tudo o que vem do navegador é hostil até o JWT ser validado.
2. **Internet → S3**: o navegador fala direto com o S3, mas só com URLs que a API assinou para uma
   chave do próprio usuário.
3. **Dentro do cluster**: serviços se autenticam no RabbitMQ e no Redis, mas confiam na rede interna
   (ver riscos aceitos).
4. **Cluster → SMTP**: saída de e-mail, sem dados além do nome do arquivo e do link.

## STRIDE por elemento

| Categoria | Elemento | Ameaça | Mitigação | Onde | Risco residual |
|---|---|---|---|---|---|
| **S**poofing | API | Usar a conta de outro usuário adivinhando a senha (força bruta) | Rate limit do login no Redis: 10 tentativas por IP e 5 por e-mail a cada 15 min; resposta igual para e-mail inexistente e senha errada, com hash fictício para não vazar pelo tempo | Design da API §5, [ADR 0010](../adr/0010-autenticacao-dentro-da-api.md) | Ataque distribuído por muitos IPs contra muitos e-mails; aceito (sem WAF no Academy) |
| Spoofing | API | Forjar ou reutilizar um JWT | HS256 com segredo de 32+ caracteres em Secret do Kubernetes; expiração de 1 h | ADR 0010, `secrets.jwtSecret` do chart | Token roubado vale até expirar (sem revogação; não-objetivo do design) |
| Spoofing | SSE | Token vazar em log, histórico ou proxy por ir na query string | O `EventSource` usa o cookie de sessão, nunca token em URL; log de acesso não grava query string, `Authorization` nem cookies | Design da API §5 e §16, [ADR 0008](../adr/0008-progresso-em-tempo-real-via-sse-e-redis-pub-sub.md) | — |
| Spoofing | Navegador | Outro site disparar ações com a sessão do usuário (CSRF) | Cookie `SameSite=Strict`; front e API na mesma origem | [ADR 0010](../adr/0010-autenticacao-dentro-da-api.md) | — |
| Spoofing | Navegador | Roubar o token por XSS | Cookie `HttpOnly`, que o JavaScript não lê | ADR 0010 | Um XSS ainda age com a sessão enquanto a página está aberta |
| Spoofing | RabbitMQ | Mensagem forjada na fila por quem não é um serviço do Scyther | Usuário e senha no broker (sem `guest`); broker só acessível dentro do cluster; payload validado contra o JSON Schema (chaves só no formato `uploads/{uuid}/{uuid}/source`) | `definitions.json`, [contratos](../contracts/README.md), [ADR 0015](../adr/0015-trust-the-cluster-internal-network.md) | Um serviço comprometido dentro do cluster consegue publicar; aceito na ADR 0015 |
| **T**ampering | S3 | Enviar um arquivo para a chave de outro usuário | A URL pré-assinada é gerada pela API para `uploads/{userId}/{videoId}/source` do dono, vale 15 min e só para `UploadPart` daquele multipart | [ADR 0003](../adr/0003-upload-e-download-direto-no-s3-por-url-pre-assinada.md) | Reuso da URL dentro dos 15 min pelo próprio dono (sobrescreve o próprio vídeo; sem impacto em terceiros) |
| Tampering | S3 | Declarar um tamanho e enviar outro | `complete` faz `HEAD` e compara com `sizeBytes`; divergência → `FAILED` com `SIZE_MISMATCH` e o objeto é apagado | Design da API §7 | — |
| Tampering | RabbitMQ | Mensagem repetida aplicada duas vezes (redelivery, reenvio manual da DLQ) | Idempotência por `messageId` (`processed_events` na API, `SET NX` no notification) e chaves de saída determinísticas no worker; eventos de execução anterior descartados pelo `execution` | [ADR 0006](../adr/0006-idempotencia-por-message-id-e-chaves-deterministicas.md) | Um e-mail duplicado se o notification morrer entre o envio e marcar `sent` (documentado no README do serviço) |
| Tampering | Imagens | Imagem com dependência vulnerável ou adulterada | Trivy no CI (CRITICAL/HIGH com correção falham), actions fixadas por SHA, push no ECR em job separado do scanner | Workflows de CI | Vulnerabilidade sem correção publicada (`ignore-unfixed`) |
| **R**epudiation | API | Usuário nega ter enviado ou apagado um vídeo | `created_at`, `queued_at`, `completed_at` por vídeo; logs JSON com `userId`, `videoId` e `traceId` no Loki | Design §5.10 e §5.12 | Logs com retenção de 3 dias (custo do Academy); aceito |
| **I**nformation disclosure | API | Ver ou baixar vídeo de outro usuário mudando o id (IDOR) | Toda consulta filtra pelo `user_id` do token; vídeo de outro usuário responde 404, nunca 403 | Design da API §6 | — |
| Information disclosure | S3 | Bucket público ou link de download que vaza | Bucket privado; download por 302 para URL pré-assinada de 5 min depois de checar o dono; CORS só para a origem do front | ADR 0003, `local/s3/cors.json` | Quem recebe o link tem 5 min para usá-lo; aceito |
| Information disclosure | Internet → ingress | Senha e cookie capturados na rede | Nenhuma no Academy: o endereço do NLB é HTTP. Com domínio e certificado, ligar o TLS no ingress e o `COOKIE_SECURE` | [ADR 0013](../adr/0013-implantacao-moldada-pelo-aws-academy.md), [design do front](../superpowers/specs/2026-12-29-scyther-web-design.md) §12 | Tráfego legível por quem está no caminho; aceito no ambiente de demonstração, com contas de teste |
| Information disclosure | Segredos | Senhas e chaves no repositório ou nas imagens | Kubernetes Secrets (na AWS, criado pelo `scyther-infra` com senhas geradas e referenciado via `existingSecret`); nada em values versionado além dos padrões locais; credenciais da AWS só como secrets do GitHub; LabRole em vez de chaves no S3 | `scyther-chart` README, seção Segredos | Valores padrão do chart (`scyther`/`scyther`) usados por engano na nuvem; o `values-aws.yaml` exige `existingSecret` |
| Information disclosure | E-mail | E-mail expõe dados além do necessário | Só o nome do arquivo, números do resultado e o link para o front (que exige login) | Design do notification | — |
| **D**enial of service | Worker | Upload malicioso: arquivo que não é vídeo, vídeo enorme ou longo demais, vídeo que trava o ffmpeg | `ffprobe` valida antes de extrair (`INVALID_MEDIA` sem retry); limites de tamanho (2 GB) e duração (30 min); `emptyDir` com `sizeLimit`; requests/limits de CPU e memória; `-threads` do ffmpeg limitado | Design §5.6, chart `worker.workDirSizeLimit` | Não há timeout por job além do limite de duração: um vídeo válido que faça o ffmpeg girar indefinidamente ocupa um slot até o pod reiniciar. Pendente: `JOB_TIMEOUT` no worker |
| Denial of service | Worker | "Bomba de descompressão" | Não se aplica ao formato de entrada (vídeo não é descompactado como arquivo); o zip de saída é gerado pelo próprio worker | — | — |
| Denial of service | API | Pico de uploads derrubando a API | O vídeo nunca passa pela API (upload direto ao S3); HPA; a fila absorve o processamento | ADR 0003, [ADR 0007](../adr/0007-escalar-o-worker-com-keda-pela-fila.md) | Abuso de `POST /videos` por um usuário autenticado (sem cota por usuário); aceito no escopo do hackathon |
| Denial of service | RabbitMQ | Mensagem venenosa em loop | `x-delivery-limit` de 10 entregas e DLQ; mensagem inválida vai direto para a DLQ; alerta "DLQ > 0" | [ADR 0005](../adr/0005-quorum-queues-com-retry-por-filas-de-espera-e-dlq.md), [runbook de DLQ](../runbooks/dlq.md) | — |
| **E**levation of privilege | Contêineres | Escapar do contêiner ou ganhar root | Todos os serviços sem root (UID numérico), root filesystem somente leitura, `capabilities: drop [ALL]`, `allowPrivilegeEscalation: false`, `seccompProfile: RuntimeDefault` | `scyther-chart/charts/scyther/templates` | RabbitMQ, Redis e Postgres de terceiros sem root fs somente leitura; aceito |
| Elevation of privilege | Worker | Path traversal por nome de arquivo do cliente | Nenhum caminho vem do cliente: o nome original só é guardado e vai no e-mail; chaves e diretórios usam UUIDs | Design §5.16 | — |
| Elevation of privilege | AWS | Credencial da AWS com mais poder que o necessário | A `LabRole` é fixa no Academy (não dá para restringir); credenciais nunca saem do runner de deploy | [ADR 0013](../adr/0013-implantacao-moldada-pelo-aws-academy.md) | LabRole ampla. Sem IRSA (o Academy não deixa criar o provedor OIDC), os pods chegam à `LabRole` pelo IMDS (hop limit 2 no `scyther-infra`): um pod comprometido tem as permissões da conta. Aceito pela restrição do Academy |

## Pendências que saíram desta análise

- **Timeout por job no worker** (`JOB_TIMEOUT`, com `context.WithTimeout` por mensagem): fecha o
  risco residual de vídeo que trava o ffmpeg.
- **NetworkPolicy** limitando quem fala com o RabbitMQ, o Redis e o Postgres, se o CNI do EKS do
  Academy suportar (ver ADR 0015).
