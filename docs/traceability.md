# Matriz de rastreabilidade

Cada requisito do [enunciado](../_referencia/enunciado.pdf) ligado à solução, à decisão e a uma
evidência que dá para conferir. "Pendente" aponta o que ainda vai gerar a evidência.

Repositórios: [`scyther-api`](https://github.com/scyther-cutter/scyther-api), [`scyther-worker`](https://github.com/scyther-cutter/scyther-worker),
[`scyther-notification`](https://github.com/scyther-cutter/scyther-notification), [`scyther-chart`](https://github.com/scyther-cutter/scyther-chart),
[`scyther-web`](https://github.com/scyther-cutter/scyther-web), [`scyther-infra`](https://github.com/scyther-cutter/scyther-infra).

## Requisitos funcionais

| Requisito | Como é atendido | ADR / design | Evidência |
|---|---|---|---|
| Processar mais de um vídeo ao mesmo tempo | Cada pod do worker processa `WORKER_CONCURRENCY` vídeos (goroutines, prefetch igual). O KEDA adiciona pods pela profundidade da fila | [0007](adr/0007-scale-the-worker-with-keda-on-the-queue.md), design §5.6 e §5.11 | Painel "Pico: fila × workers × concluídos" do dashboard *Scyther — Operations*. No kind, o worker foi de 1 a 4 réplicas com 30 pedidos (PR [chart#4](https://github.com/scyther-cutter/scyther-chart/pull/4)) |
| Não perder requisição em picos | Upload direto ao S3, outbox transacional, publisher confirms, quorum queues, ack manual só depois do evento final, retry/DLQ, idempotência | [0003](adr/0003-direct-s3-upload-and-download-via-presigned-urls.md), [0004](adr/0004-transactional-outbox-for-publishing-commands.md), [0005](adr/0005-quorum-queues-with-retry-via-wait-queues-and-dlq.md), [0006](adr/0006-idempotency-by-message-id-and-deterministic-keys.md), design §5.5 | [`load/peak.js`](https://github.com/scyther-cutter/scyther-chart/blob/main/load/peak.js): o check "zero perda" compara solicitados com eventos finais contados no broker. Na API: [`outbox-relay.test.ts`](https://github.com/scyther-cutter/scyther-api/blob/main/test/outbox-relay.test.ts) ("keeps the request while the broker is down and publishes it later") e [`worker-events.test.ts`](https://github.com/scyther-cutter/scyther-api/blob/main/test/worker-events.test.ts) ("applies an event delivered twice only once", "goes through the wait queues to the DLQ while Postgres is down"). Relatório do k6 pela API (`MODE=api`): pendente |
| Protegido por usuário e senha | Cadastro e login na API, senha argon2id, JWT HS256, rate limit no login | [0010](adr/0010-authentication-inside-the-api.md), design §5.7 | Front: [`src/auth`](https://github.com/scyther-cutter/scyther-web/tree/main/src/auth) (`sign-in.test.tsx`, `sign-up.test.tsx`, `session.test.tsx`), e o E2E, que cadastra e entra antes de cada cenário. API: [`auth.test.ts`](https://github.com/scyther-cutter/scyther-api/blob/main/test/auth.test.ts) (cadastro, login, cookie de sessão e token adulterado ou vencido) e [`login-rate-limit.test.ts`](https://github.com/scyther-cutter/scyther-api/blob/main/test/login-rate-limit.test.ts) ("the 6th attempt for an e-mail answers 429, even with the right password") |
| Listagem de status dos vídeos do usuário | `GET /videos` paginado e filtrado pelo `user_id` do token; progresso ao vivo por SSE | [0008](adr/0008-real-time-progress-via-sse-and-redis-pub-sub.md), design §5.7 | Front: [`src/videos`](https://github.com/scyther-cutter/scyther-web/tree/main/src/videos) (`video-list.test.tsx`, `live-videos.test.tsx`, `connection.test.tsx`), e o E2E, que vê o vídeo chegar a "Concluído" e a "Falhou". API: [`video-queries.test.ts`](https://github.com/scyther-cutter/scyther-api/blob/main/test/video-queries.test.ts) ("lists only the videos of the user, from the newest to the oldest", "filters by status, also across pages") e [`video-events.test.ts`](https://github.com/scyther-cutter/scyther-api/blob/main/test/video-events.test.ts) ("receives the progress of its own videos only") |
| Notificar o usuário em caso de erro | `scyther-notification` consome `evt.video.failed` e manda e-mail (também avisa a conclusão) | [0014](adr/0014-email-via-mailpit-with-configurable-smtp.md), [design do notification](superpowers/specs/2026-12-06-scyther-notification-design.md) | `test/integration/notification.test.ts`: "evt.video.failed becomes an e-mail to the user" e "with SMTP down, the message goes through the wait queues and lands in the DLQ" |

## Requisitos técnicos

| Requisito | Como é atendido | ADR / design | Evidência |
|---|---|---|---|
| Persistir os dados | PostgreSQL (estado, só a API acessa), S3 (vídeos, zips, miniaturas), Redis (progresso efêmero, idempotência do notification) | [0002](adr/0002-one-repository-per-component-and-single-data-owner.md), design §5.10, diagrama UML 12 | Migrations em [`scyther-api/migrations`](https://github.com/scyther-cutter/scyther-api/tree/main/migrations) |
| Arquitetura escalável | Serviços stateless, fila como buffer, KEDA no worker, HPA na API e no notification | [0007](adr/0007-scale-the-worker-with-keda-on-the-queue.md), design §5.11 | `charts/scyther/templates/worker.yaml` (ScaledObject) e o teste no kind descrito acima |
| Versionado no GitHub | Organização `scyther-cutter`, um repositório por componente, `main` protegida | [0002](adr/0002-one-repository-per-component-and-single-data-owner.md) | Links acima |
| Testes que garantam a qualidade | Unitários, integração com Testcontainers, contrato (JSON Schema nos dois lados), carga com k6. Gate de cobertura: 100% no worker, 80% nos serviços Bun | design §5.13, [`contracts`](contracts/README.md) | `make cover` do worker (`TestWorkerEndToEnd`, `TestProcessVideo*`) e `make cover` do notification no CI. `bun test` da API no CI, com a aplicação composta em [`test/`](https://github.com/scyther-cutter/scyther-api/tree/main/test) e os unitários ao lado do código. E2E com Playwright contra o compose completo: [`e2e/video-flow.e2e.ts`](https://github.com/scyther-cutter/scyther-web/blob/main/e2e/video-flow.e2e.ts), com "sign up, upload a video, follow it to the end and download the frames" e "upload a file that is not a video and see why it failed". Roda localmente, com o comando no [README](https://github.com/scyther-cutter/scyther-web#e2e) |
| CI/CD | GitHub Actions por repositório: lint, testes com gate, contratos, SonarCloud, build + Trivy, push no ECR; deploy manual com `helm upgrade` | design §5.14 | `.github/workflows/ci.yml` em cada serviço; `deploy.yml` no `scyther-chart` |
| Containers | Docker (imagens distroless/slim, sem root) + Kubernetes (EKS) e Docker Compose | [0013](adr/0013-deployment-shaped-by-aws-academy.md) | Dockerfiles dos serviços; `charts/scyther`; `compose.full.yaml` |
| Mensageria | RabbitMQ, exchange topic `scyther.events`, quorum queues, retry por filas de espera, DLQ | [0005](adr/0005-quorum-queues-with-retry-via-wait-queues-and-dlq.md), diagrama UML 11 | [`local/rabbitmq/definitions.json`](https://github.com/scyther-cutter/scyther-chart/blob/main/local/rabbitmq/definitions.json) e teste "a recoverable failure comes back through the 5s queue and completes on attempt 2" do worker |
| Banco de dados | PostgreSQL + Redis | design §5.10 | Migrations da API |
| Monitoramento | Prometheus + Grafana, com Loki (logs), Tempo (trace) e Alloy | design §5.12, [SLOs](observability/slos.md) | Dashboard *Scyther — Operations* e alertas em `charts/scyther/values.yaml` |

## Entregáveis

| Entregável | Onde |
|---|---|
| Documentação da arquitetura | [Design](superpowers/specs/2026-11-18-scyther-hackathon-design.md), [ADRs](adr/README.md), [C4](diagrams/c4.md), [UML](diagrams/README.md), [contratos](contracts/README.md), [protótipo vs. Scyther](prototype-vs-scyther.md), [modelo de ameaças](security/threat-model.md), [SLOs](observability/slos.md), [runbooks](runbooks/README.md) |
| Script de criação do banco | [`scyther-api/migrations`](https://github.com/scyther-cutter/scyther-api/tree/main/migrations) |
| Script dos outros recursos | Topologia do RabbitMQ (`scyther-chart/local/rabbitmq/definitions.json`), bucket com CORS e lifecycle (`scyther-chart/local/s3`), chart Helm (`scyther-chart/charts/scyther`). Terraform da AWS (VPC, EKS, RDS, S3, ECR, addons e Secret do cluster) em [`scyther-infra`](https://github.com/scyther-cutter/scyther-infra) |
| Links do GitHub | [Organização `scyther-cutter`](https://github.com/scyther-cutter) |
| Vídeo de até 10 minutos | [Roteiro](video-script.md). Gravação: pendente |
