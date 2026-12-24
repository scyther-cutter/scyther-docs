# Vídeos presos em QUEUED ou PROCESSING

> Ainda não executado. Depende da varredura da API (issue #22).

## Sintoma

Usuário vê o vídeo em "Na fila" ou "Processando" por muito tempo. Sem alerta próprio: a varredura
da API republica sozinha os `QUEUED` parados.

## Como confirmar

1. Quantos e há quanto tempo (com acesso ao Postgres):

   ```sql
   SELECT status, count(*), min(queued_at) AS mais_antigo
   FROM videos
   WHERE status IN ('QUEUED', 'PROCESSING')
   GROUP BY status;
   ```

   O `updated_at` não serve aqui: a varredura o renova a cada reenvio.

2. A fila e o worker estão andando? Se não, é o runbook de [fila parada](stalled-queue.md).
3. A API está consumindo `scyther-api.inbox`? Mensagens acumulando nessa fila indicam a API sem
   consumir:

   ```sh
   curl -s -u "$RABBITMQ_USER:$RABBITMQ_PASSWORD" http://localhost:15672/api/queues/%2F/scyther-api.inbox \
     | python3 -c "import json,sys;q=json.load(sys.stdin);print('mensagens',q.get('messages'),'consumidores',q.get('consumers'))"
   ```

## Ação

| Achado | Ação |
|---|---|
| `QUEUED`, com o pedido ainda na outbox | A varredura não refaz um pedido que não saiu. É o runbook de [outbox pendente](outbox-backlog.md) |
| `QUEUED`, com o último pedido publicado há mais de 30 min (`STUCK_QUEUED_MINUTES`) | A varredura roda a cada minuto e refaz o pedido sozinha. Se não aconteceu, ver logs da API (`{service="api"} |= "Sweep"`): `Sweep finished` com `sweep` igual a `requeue-stuck-videos` é o reenvio; `Sweep failed` e `Sweep left items for the next round` trazem o erro |
| `PROCESSING` sem `evt.video.completed/failed` | O worker morreu no meio: a mensagem volta para a fila (ack manual) e outro pod conclui. Se o vídeo não está em lugar nenhum da fila, reprocesse pela API |
| `scyther-api.inbox` acumulando | API sem consumir: `kubectl -n scyther rollout restart deploy/scyther-api`. Os eventos ficam na fila e são aplicados quando ela volta |

## Como verificar

A consulta do passo 1 volta a mostrar só vídeos recentes, e o painel de status da lista do usuário
anda.
