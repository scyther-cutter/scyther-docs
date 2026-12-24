# SLOs, alertas e parâmetros da varredura

Fecha os valores que o [design](../superpowers/specs/2026-11-18-scyther-hackathon-design.md) deixou
em aberto (§5.5 item 7 e §5.12). As regras ficam em
`scyther-chart/local/observability/prometheus/alerts.yml`, copiadas no `values.yaml` do chart
(`make check` confere), e aparecem no dashboard **Scyther — Operação**.

## Medições de referência

Medido em 2026-12-12 com o chart no kind (KEDA 2.21, worker com limite de 1 vCPU,
`WORKER_CONCURRENCY=2`) e no `compose.full.yaml`:

| Cenário | Resultado |
|---|---|
| 60 pedidos, vídeo de 2 s (6 KB), 1 réplica | 60/60 finalizados; o worker não precisou escalar |
| 30 pedidos de uma vez, vídeo de 2 min em 720p (47 MB) | KEDA de 1 para 4 réplicas em menos de 20 s; fila de 30 a 0 em ~140 s; 30/30 finalizados, 0 falhas. Cerca de 35 s por vídeo por slot |
| 40 pedidos no compose, 1 réplica | 40/40 finalizados |
| S3 fora do ar durante o processamento | 3 tentativas (imediata, +5 s, +30 s), `evt.video.failed` e cópia na DLQ; reenvio depois de religar o S3 concluiu o vídeo |

Os números do Academy entram em [`infra/aws-academy.md`](../infra/aws-academy.md) quando forem
medidos no Learner Lab. Até lá, os SLOs abaixo usam as medições locais como base.

## SLIs e SLOs

| SLI | SLO | Como é medido | No dashboard |
|---|---|---|---|
| **Zero perda**: solicitados = concluídos + falhos | 100% em todo teste de pico | `load/peak.js` conta os eventos finais numa fila do broker; em produção, `scyther_api_videos_queued_total` contra `scyther_worker_jobs_total{outcome=~"completed\|failed\|exhausted"}` | Estatísticas "Solicitados", "Concluídos" e "Falhos" |
| Tempo do `complete` até `COMPLETED`, vídeo de referência (até 60 s, até ~30 MB) sem fila | p95 ≤ 60 s | `scyther_worker_job_duration_seconds{outcome="completed"}` (o tempo na fila aparece à parte no painel do pico) | "Tempo de processamento" (p50 e p95) |
| Tempo para esvaziar um pico de 200 vídeos de referência | ≤ 15 min com 6 réplicas | 200 vídeos / (6 réplicas × 2 slots) × ~35 s ≈ 10 min, com margem | "Pico: fila × workers × concluídos" |
| Sucesso do processamento de vídeos válidos | ≥ 99% | `completed / (completed + failed + exhausted + dead_letter)`, desconsiderando `INVALID_MEDIA` e `TOO_LONG` (erro do arquivo, não do sistema) | "Resultados por minuto" |
| Disponibilidade da API | ≥ 99% durante a demo | Readiness (`/ready`) e taxa de 5xx da API | Pendente: painel entra com a API |

## Alertas

| Alerta | Expressão (resumo) | Limiar e duração | Por quê | Runbook |
|---|---|---|---|---|
| `ScytherMensagensNaDLQ` | `rabbitmq_queue_messages{queue=~".+\.dlq"} > 0` | qualquer mensagem, 1 min | Toda mensagem na DLQ é um vídeo ou e-mail que precisa de decisão humana | [DLQ](../runbooks/dlq.md) |
| `ScytherTaxaDeFalhaAlta` | falhas definitivas ÷ finalizados em 10 min | > 20% por 5 min | Nos testes a taxa foi 0%. Falhas legítimas vêm de arquivos inválidos de um usuário; 20% em 10 min indica problema no sistema (S3, ffmpeg, bug) e não um arquivo ruim isolado | [DLQ](../runbooks/dlq.md) |
| `ScytherFilaParada` | mensagens prontas em `scyther-worker.process` e nenhum `scyther_worker_jobs_in_flight > 0` | 5 min | Fila esperando sem nenhum vídeo em processamento significa worker fora ou sem consumir. Não dispara com backlog normal (workers ocupados com vídeos longos), que é trabalho do KEDA | [Fila parada](../runbooks/stalled-queue.md) |
| `ScytherOutboxPendente` | `scyther_api_outbox_oldest_pending_seconds > 120` | 2 min | O relay publica em segundos; 2 min de atraso só acontece com RabbitMQ fora ou relay parado | [Outbox pendente](../runbooks/outbox-backlog.md) |
| `ScytherEmailsNaoEnviados` | `increase(scyther_notification_messages_total{result="dead_letter"}[10m]) > 0` | 1 min | Um e-mail esgotou as 3 tentativas (SMTP fora) | [DLQ](../runbooks/dlq.md) |

`ScytherFilaParada` foi testado de verdade: com o worker parado e 3 pedidos na fila, a expressão
retornou 3; ao religar o worker, voltou a vazio. A expressão anterior ("nenhum job terminou em
10 min") daria falso positivo com um vídeo de 30 min ocupando todos os slots.

`ScytherOutboxPendente` depende de a API expor `scyther_api_outbox_oldest_pending_seconds` (gauge
com a idade da linha mais antiga sem `published_at`, issue #31). Até lá a regra existe e não dispara.

## Parâmetros da varredura (§5.5 item 7)

| Parâmetro | Valor | Justificativa |
|---|---|---|
| `STUCK_QUEUED_MINUTES` | 30 | Conta da publicação do último pedido. O pior caso legítimo de espera na fila é um pico de 200 vídeos de referência, ~10 min com 6 réplicas. 30 min dá 3× de margem e evita o anti-objetivo da API de republicar em massa durante o k6. Republicar é seguro pela idempotência (ADR 0006), então o custo de um falso positivo é só trabalho repetido |
| `ABANDON_AFTER_HOURS` | 24 | Mesmo prazo do lifecycle que aborta multipart incompleto (1 dia, ADR 0009): depois disso as partes já não existem |
| `RETENTION_DAYS` | 7 | Lifecycle de `uploads/` e `outputs/` (ADR 0009) |
| `SWEEP_INTERVAL_MS` | 60000 (1 min) | Barato (as consultas de vídeos filtram por `status`, coberto pelo índice `(status, updated_at)`, e as tabelas da limpeza guardam só 7 dias) e mantém o atraso de detecção pequeno perto dos limiares acima |
