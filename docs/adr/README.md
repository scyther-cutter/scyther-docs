# ADRs — Scyther

Registro das decisões de arquitetura difíceis de reverter, surpreendentes sem contexto e fruto de uma escolha real entre alternativas. O contexto completo está no [design](../superpowers/specs/2026-11-18-scyther-hackathon-design.md).

Status: `accepted` = decidida pela equipe; `proposed` = decisão tomada no design (§8) que ainda pode ser contestada.

| # | Decisão | Status |
|---|---|---|
| [0001](0001-worker-in-go-api-and-notifier-in-bun.md) | Worker em Go, API e notifier em Bun | accepted |
| [0002](0002-one-repository-per-component-and-single-data-owner.md) | Um repositório por componente e dono único dos dados | accepted |
| [0003](0003-direct-s3-upload-and-download-via-presigned-urls.md) | Upload e download direto no S3 por URL pré-assinada | accepted |
| [0004](0004-transactional-outbox-for-publishing-commands.md) | Outbox transacional para publicar comandos | accepted |
| [0005](0005-quorum-queues-with-retry-via-wait-queues-and-dlq.md) | Quorum queues, retry por filas de espera e DLQ | accepted |
| [0006](0006-idempotency-by-message-id-and-deterministic-keys.md) | Idempotência por messageId e chaves determinísticas | accepted |
| [0007](0007-scale-the-worker-with-keda-on-the-queue.md) | Escalar o worker com KEDA pela profundidade da fila | accepted |
| [0008](0008-real-time-progress-via-sse-and-redis-pub-sub.md) | Progresso em tempo real via SSE e Redis pub/sub | proposed |
| [0009](0009-expiration-via-s3-lifecycle.md) | Expiração por lifecycle do S3, mantendo o original por 7 dias | accepted |
| [0010](0010-authentication-inside-the-api.md) | Autenticação dentro da scyther-api | proposed |
| [0011](0011-worker-downloads-the-video-to-ephemeral-disk.md) | Worker baixa o vídeo para disco efêmero | proposed |
| [0012](0012-uncompressed-zip-streamed-to-s3.md) | Zip sem compressão, em streaming para o S3 | accepted |
| [0013](0013-deployment-shaped-by-aws-academy.md) | Implantação moldada pelo AWS Academy | proposed |
| [0014](0014-email-via-mailpit-with-configurable-smtp.md) | E-mail via Mailpit, com SMTP real configurável | proposed |
| [0015](0015-trust-the-cluster-internal-network.md) | Confiança na rede interna do cluster, sem assinar mensagens | proposed |

Novas ADRs seguem a numeração sequencial (`NNNN-slug.md`) e entram nesta tabela.
