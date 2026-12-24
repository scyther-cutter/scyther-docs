# scyther-api Implementation Plan

> **For agentic workers:** implemente fatia por fatia, test-first. Cada fatia é um branch e um PR
> para a `main` da `scyther-api`. Steps usam checkbox (`- [ ]`).

**Goal:** completar a `scyther-api` sobre a fundação existente: auth, ciclo de vida do vídeo,
outbox, inbox, SSE e jobs.

**Architecture:** Clean Architecture no layout do Bunzina (`domain`, `application`,
`adapters/{input,output}`, `api`). Um processo faz HTTP, relay, consumidor e jobs em N réplicas.

**Tech Stack:** Bun 1.4, Elysia, zod 4, `Bun.SQL`, `@aws-sdk/client-s3` +
`@aws-sdk/s3-request-presigner`, `amqplib`, `RedisClient` do Bun, `jose`, `@lucas-pmelo/logger`,
OpenTelemetry, prom-client, Ajv 2020 + `ajv-formats`, testcontainers, oxlint/oxfmt.

**Status:** implementado na `main` da `scyther-api`. As caixas das fatias não foram marcadas.

**Spec:** [`2026-12-12-scyther-api-design.md`](../specs/2026-12-12-scyther-api-design.md)

## Global Constraints

- Branches em inglês; commits e títulos de PR em inglês no Conventional Commits; corpo de PR em
  português. Nada direto na `main`.
- Evitar comentários no código.
- Migrations novas a partir de `005`; nunca editar as que já estão na `main`.
- Erros `{ error: { code, message } }`; vídeo de outro usuário → 404.
- Nenhum token em URL; log de acesso sem query string nem `Authorization`.
- Cobertura ≥ 80% (`bun test`).
- Código no padrão do §3 do spec: casos de uso e controllers em classes, um controller por ação,
  presenters, rota e schema em `src/api/<módulo>/<ação>/` e dependências em `src/container.ts`. As
  classes não importam o container.
- Testes em dois níveis (§17 do spec): a aplicação composta (`createApp()` com containers reais,
  `setSystemTime` para o tempo, `runOnce()` nos jobs) e unitários ao lado do código, com os fakes de
  `test/support/fakes.ts`. A máquina de estados tem testes de tabela.
- `contracts/` sincronizado com o `scyther-docs` (`make sync-contracts`, `make check-contracts`).

## Review Focus

- Reentrega atrasada de `evt.video.completed` depois de um reprocessamento → descartada
  (`occurredAt` < `queued_at`).
- `complete` chamado duas vezes → uma linha só na outbox.
- Duas réplicas do relay → cada linha publicada por uma só.
- Postgres fora durante o consumo → `x-api-attempt` incrementa, depois DLQ; nunca ack antes do
  commit.
- Usuário A pedindo vídeo de B em qualquer rota → 404.
- SSE em réplica diferente da que consumiu o evento → status chega.

---

### Fatia 0: OTel mínimo

**Files:** `src/observability/tracing.ts`, `src/main.ts`, `src/config.ts`, `Makefile`,
`contracts/`

- [ ] SDK OTel (`@opentelemetry/sdk-trace` + OTLP proto, sem `@elysiajs/opentelemetry` nem
      `sdk-node`, que o Trivy reprova) com exportador opcional (sem endpoint, não exporta) e propagador W3C.
- [ ] Conferir o scan do Trivy no CI com as dependências novas.
- [ ] Spans HTTP no Elysia; helper para injetar/extrair `traceparent` em headers arbitrários.
- [ ] `Makefile` com `sync-contracts`/`check-contracts` (`DOCS ?= ../scyther-docs`) e cópia de
      `contracts/`.
- [ ] Teste: `traceparent` de entrada vira pai do span da rota.
- [ ] PR `feat(api): add tracing foundation`.

### Fatia 1: Auth

**Files:** `src/domain/user/**`, `src/application/ports/{password-hasher,token-service}.ts`,
`src/application/use-cases/auth/{register,login,get-current-user}.use-case.ts`,
`src/adapters/output/{postgres/user-repository,jwt/jose-token-service}.ts`,
`src/adapters/input/http/auth/**`, `src/api/auth/**`, `src/api/middleware/{auth,errors}.ts`,
`src/container.ts`

- [ ] Value objects `Email` (trim + lowercase) e `Password` (8 a 72).
- [ ] `register`: 409 `EMAIL_TAKEN` em duplicata (unique violation do Postgres).
- [ ] `login`: 401 `INVALID_CREDENTIALS` igual para e-mail inexistente e senha errada, com
      verificação contra hash fictício.
- [ ] Guard Bearer que injeta `userId`; 401 sem token, token inválido ou expirado.
- [ ] `GET /me`.
- [ ] Formato de erro padrão num handler `onError` global.
- [ ] `createApp()` e o harness de teste com containers (Postgres, RabbitMQ, Redis, S3), que
      preenche o ambiente antes de importar a aplicação; testes de cadastro, login e `/me` por HTTP.
- [ ] PR `feat(api): add user registration and login`.

### Fatia 2: Criar vídeo e `complete`

**Files:** `migrations/005_add_upload_id_and_reprocess_count.sql`, `src/domain/video/**`,
`src/application/ports/{object-storage,clock}.ts`,
`src/application/use-cases/video/{create-video,complete-upload}.use-case.ts`,
`src/adapters/output/{postgres/video-repository,postgres/outbox,s3/s3-object-storage}.ts`,
`src/adapters/input/http/video/**`, `src/api/video/**`

- [ ] Migration `005`: `videos.upload_id text`; renomear `attempts` → `reprocess_count`.
- [ ] Entidade `Video` e máquina de estados pura (todas as transições da §8 do spec já aqui, com
      motivo de descarte), com testes de tabela.
- [ ] `create-video`: validações da §6, multipart iniciado, URLs de parte (16 MiB, 15 min).
- [ ] Dois clientes S3: um para as chamadas da API (`S3_ENDPOINT`) e um para o presign
      (`S3_PUBLIC_ENDPOINT`, `localhost:9000` no compose), ambos path-style quando
      `S3_FORCE_PATH_STYLE` é `true`, como no compose.
- [ ] `complete-upload`: idempotente em `QUEUED`+; `UPLOAD_EXPIRED`; `SIZE_MISMATCH` apaga o
      objeto e vai para `FAILED`; caminho feliz grava status, `queued_at`, `expires_at` e outbox
      com `traceparent` numa transação.
- [ ] Teste de contrato: payload do `cmd.video.process` valida contra o schema.
- [ ] Testes pela aplicação composta: upload real das partes nas URLs pré-assinadas, `complete`
      e o `cmd` lido de uma fila de teste.
- [ ] PR `feat(api): create videos with presigned multipart upload`.

### Fatia 3: Outbox relay

**Files:** `src/application/ports/{message-publisher,outbox}.ts`,
`src/application/use-cases/outbox/publish-outbox.use-case.ts`,
`src/adapters/output/amqp/amqp-message-publisher.ts`, `src/adapters/input/messaging/outbox-relay.ts`

- [ ] Conexão AMQP com reconexão e canal com confirms.
- [ ] Relay: lote com `FOR UPDATE SKIP LOCKED`, publica com propriedades do README dos contratos,
      marca `published_at` só depois do confirm; intervalo configurável.
- [ ] Métrica de linhas pendentes.
- [ ] Integração (RabbitMQ container): duas instâncias do relay não publicam a mesma linha;
      broker fora → linha continua pendente e sai quando volta.
- [ ] PR `feat(api): publish outbox messages with confirms`.

### Fatia 4: Inbox e máquina de estados

**Files:** `src/application/use-cases/video/apply-worker-event.use-case.ts`,
`src/adapters/input/messaging/{amqp-consumer,inbox-handler,worker-event-decoder}.ts`,
`src/adapters/output/postgres/video-repository.ts`

- [ ] Decoder que ignora campos desconhecidos; malformado → DLQ.
- [ ] `apply-worker-event`: `processed_events` + transição na mesma transação; descarta
      `occurredAt` < `queued_at`, transição inválida e `videoId` inexistente (log + métrica).
- [ ] Retry com `x-api-attempt` nas filas `.retry.5s`/`.retry.30s`, depois `.dlq`; ack só depois
      do commit.
- [ ] Teste de contrato: os `examples/` de evento passam pelo consumidor real.
- [ ] Integração ponta a ponta com RabbitMQ e Postgres.
- [ ] PR `feat(api): consume worker events into the video state machine`.

### Fatia 5: Listagem, detalhe e download

**Files:** `src/application/ports/progress-store.ts`,
`src/application/use-cases/video/{list-videos,get-video,get-video-file-url}.use-case.ts`,
`src/adapters/output/redis/redis-progress-store.ts`, `src/adapters/input/http/video/**`,
`src/api/video/{list-videos,get-video,download-video}/**`

- [ ] `GET /videos` com keyset (`created_at`, `id`), cursor base64url, filtro por status.
- [ ] `GET /videos/:id` com último progresso do Redis (ausente se o Redis falhar).
- [ ] `GET /videos/:id/download`: 302 (5 min); `NOT_READY` fora de `COMPLETED`; `EXPIRED`.
- [ ] Rodar o caminho principal com o worker no compose e registrar no README.
- [ ] PR `feat(api): list, show and download videos`.

### Fatia 6: SSE

**Files:** `src/application/ports/{status-publisher,video-updates}.ts`,
`src/application/use-cases/video/follow-videos.use-case.ts`,
`src/adapters/output/redis/{redis-status-publisher,redis-subscriber,redis-video-updates}.ts`,
`src/adapters/input/http/sse/event-streams.ts`, `src/api/video/stream-video-events/**`

- [ ] Publicar o resumo em `user:{userId}:videos` depois de toda mudança de status.
- [ ] Conexão SSE: snapshot, assinatura dinâmica de `video:{id}:progress`, `event: status` /
      `event: progress`, heartbeat de 15 s, limpeza ao desconectar.
- [ ] Métrica de conexões abertas.
- [ ] Integração: evento consumido por uma instância chega ao SSE aberto em outra.
- [ ] PR `feat(api): stream video progress over sse`.

### Fatia 7: Jobs

**Files:** `src/application/ports/lock-runner.ts`, `src/adapters/input/jobs/**`,
`src/application/use-cases/video/{abandon-stale-uploads,expire-videos,requeue-stuck-videos}.use-case.ts`,
`src/application/use-cases/outbox/prune-messages.use-case.ts`

- [ ] Agendador simples com `pg_try_advisory_lock` por job.
- [ ] Abandonados (24 h, aborta multipart), expirados, QUEUED parado (30 min, nova linha na
      outbox), limpeza (7 dias).
- [ ] PR `feat(api): add sweeper jobs`.

### Fatia 8: Extras

- [ ] `POST /videos/:id/reprocess` (§9 do spec).
- [ ] `GET /videos/:id/thumbnail`.
- [ ] `DELETE /videos/:id` (§14).
- [ ] Rate limit do login no Redis (§5).
- [ ] Um PR por item, `feat(api): …`.
