# Vídeos presos em QUEUED ou PROCESSING

> Ainda não executado: depende da API (consumo de eventos, issue #19; varredura, issue #22).

## Sintoma

Usuário vê o vídeo em "Na fila" ou "Processando" por muito tempo. Sem alerta próprio: a varredura
da API republica sozinha os `QUEUED` parados.

## Como confirmar

1. Quantos e há quanto tempo (com acesso ao Postgres):

   ```sql
   SELECT status, count(*), min(updated_at) AS mais_antigo
   FROM videos
   WHERE status IN ('QUEUED', 'PROCESSING')
   GROUP BY status;
   ```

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
| `QUEUED` há mais de 30 min (`STUCK_QUEUED_MINUTES`) | A varredura republica sozinha a cada minuto. Se não aconteceu, ver logs da API (`{service="api"} |= "varredura"`) |
| `PROCESSING` sem `evt.video.completed/failed` | O worker morreu no meio: a mensagem volta para a fila (ack manual) e outro pod conclui. Se o vídeo não está em lugar nenhum da fila, reprocesse pela API |
| `scyther-api.inbox` acumulando | API sem consumir: `kubectl -n scyther rollout restart deploy/scyther-api`. Os eventos ficam na fila e são aplicados quando ela volta |

## Como verificar

A consulta do passo 1 volta a mostrar só vídeos recentes, e o painel de status da lista do usuário
anda.
