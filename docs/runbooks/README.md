# Runbooks

Um arquivo por situação: **sintoma → como confirmar → ação → como verificar**. Os alertas do
Prometheus apontam para cá pelo `runbook_url`.

Os comandos assumem o namespace `scyther` no cluster, ou o `compose.full.yaml` do `scyther-chart`
no ambiente local. Painéis citados são do dashboard **Scyther — Operação**.

| Runbook | Alerta | Executado de verdade |
|---|---|---|
| [Mensagens na DLQ](dlq.md) | `ScytherMensagensNaDLQ`, `ScytherTaxaDeFalhaAlta`, `ScytherEmailsNaoEnviados` | Sim, no compose em 2026-12-12 (S3 fora → DLQ → reenvio) |
| [Fila parada](stalled-queue.md) | `ScytherFilaParada` | Sim, no compose em 2026-12-12 (worker parado) |
| [Vídeos presos em QUEUED ou PROCESSING](stuck-videos.md) | — | Ainda não |
| [Outbox pendente](outbox-backlog.md) | `ScytherOutboxPendente` | Ainda não. O alerta depende de uma métrica da API (issue #31) |
| [Sessão do AWS Academy expirada](academy-session.md) | — | Não: precisa do Learner Lab ([aws-academy.md](../infra/aws-academy.md)) |
| [Plano B: demo no compose local](plan-b-compose.md) | — | Sim, em 2026-12-12 (stack completa + k6 com 40 pedidos) |

Acesso rápido no cluster:

```sh
kubectl -n scyther port-forward svc/scyther-rabbitmq 15672:15672   # painel do RabbitMQ
kubectl -n scyther port-forward svc/grafana 3000:80                  # Grafana (admin / senha do values)
kubectl -n scyther port-forward svc/prometheus 9090:80               # Prometheus
```

No compose: RabbitMQ em http://localhost:15672, Grafana em http://localhost:3001, Prometheus em
http://localhost:9090.

Os comandos que falam com o RabbitMQ leem as credenciais de `RABBITMQ_USER` e `RABBITMQ_PASSWORD`.
No cluster, a senha é gerada pelo `scyther-infra` e fica na `AMQP_URL` do Secret:

```sh
export RABBITMQ_USER=scyther
export RABBITMQ_PASSWORD=$(kubectl -n scyther get secret scyther-secrets -o jsonpath='{.data.AMQP_URL}' \
  | base64 -d | sed -E 's#^amqp://[^:]+:([^@]+)@.*#\1#')
```

No compose, use o usuário e a senha da tabela de endereços do README do `scyther-chart`.
