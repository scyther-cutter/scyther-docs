# Fila parada

## Sintoma

Alerta `ScytherQueueStalled`: `scyther-worker.process` tem mensagens prontas e nenhum vídeo está em
processamento há 5 min. No painel do pico, "prontas na fila" sobe e "workers" está em zero ou
parado.

## Como confirmar

1. Há workers de pé e prontos?

   ```sh
   kubectl -n scyther get deploy scyther-worker
   kubectl -n scyther get pods -l app.kubernetes.io/component=worker
   kubectl -n scyther get scaledobject scyther-worker
   ```

   No compose: `docker compose -f compose.full.yaml ps worker`.

2. A fila tem consumidores?

   ```sh
   curl -s -u "$RABBITMQ_USER:$RABBITMQ_PASSWORD" http://localhost:15672/api/queues/%2F/scyther-worker.process \
     | python3 -c "import json,sys;q=json.load(sys.stdin);print('prontas',q.get('messages_ready'),'consumidores',q.get('consumers'))"
   ```

3. Logs do worker (`{service="worker"}` no Loki ou `kubectl -n scyther logs deploy/scyther-worker`).

## Ação

| Achado | Ação |
|---|---|
| Nenhum pod / `0/0` réplicas | `ScaledObject` com `READY=False`: `kubectl -n scyther describe scaledobject scyther-worker`. Causa comum: o KEDA não alcança o RabbitMQ (a `AMQP_URL` do Secret precisa do FQDN `scyther-rabbitmq.scyther.svc`). Contorno imediato: `kubectl -n scyther scale deploy scyther-worker --replicas=2` |
| Pods em `CrashLoopBackOff` | `kubectl -n scyther logs <pod> --previous`. "configuração inválida" → Secret ou values; "conectando ao RabbitMQ" → ver o pod `scyther-rabbitmq-0` |
| Pods `Pending` | Falta CPU no node group: `kubectl -n scyther describe pod <pod>`. Reduza `worker.resources.requests.cpu` ou `worker.autoscaling.maxReplicas` (ver [aws-academy.md](../infra/aws-academy.md)) |
| Pods prontos, `consumers` = 0 | O consumer caiu e o processo não saiu: `kubectl -n scyther rollout restart deploy/scyther-worker` |
| `Evicted` por disco | `emptyDir` estourou o `sizeLimit`: aumente `worker.workDirSizeLimit` ou reduza `worker.concurrency` |

## Como verificar

- `consumers` > 0 e "prontas na fila" caindo no painel.
- Log "vídeo processado" voltando a aparecer.
- O alerta resolve quando um vídeo entra em processamento.

## Execução registrada

2026-12-12, `compose.full.yaml`: `docker compose -f compose.full.yaml stop worker` e 3 pedidos
publicados. A expressão do alerta retornou 3 (dispararia depois de 5 min). Com
`docker compose -f compose.full.yaml start worker`, os 3 foram processados e a expressão voltou a
vazio.
