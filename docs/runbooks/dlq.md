# Mensagens na DLQ

## Sintoma

Alerta `ScytherMensagensNaDLQ` (label `queue`), `ScytherTaxaDeFalhaAlta` ou
`ScytherEmailsNaoEnviados`. Painel "Nas DLQs" maior que zero.

## Como confirmar

1. Qual DLQ e quantas mensagens:

   ```sh
   curl -s -u "$RABBITMQ_USER:$RABBITMQ_PASSWORD" http://localhost:15672/api/queues \
     | python3 -c "import json,sys;[print(q['name'],q.get('messages')) for q in json.load(sys.stdin) if q['name'].endswith('.dlq') and q.get('messages')]"
   ```

2. Ver as mensagens sem tirá-las da fila (troque a fila):

   ```sh
   curl -s -u "$RABBITMQ_USER:$RABBITMQ_PASSWORD" -X POST -H 'content-type: application/json' \
     -d '{"count":10,"ackmode":"ack_requeue_true","encoding":"auto"}' \
     http://localhost:15672/api/queues/%2F/scyther-worker.process.dlq/get \
     | python3 -c "import json,sys;[print(m['properties'].get('message_id'), m['properties'].get('headers',{}).get('x-death',[{}])[0].get('reason'), m['payload'][:200]) for m in json.load(sys.stdin)]"
   ```

3. Achar a causa nos logs pelo `videoId` (Grafana → Explore → Loki):

   ```
   {service="worker"} |= "<videoId>"
   ```

## Ação

Depende da fila e de como a mensagem chegou lá:

| Fila | Como chegou | O que fazer |
|---|---|---|
| `scyther-worker.process.dlq` | Log "falha definitiva" com código `STORAGE_ERROR` ou `FFMPEG_ERROR` (esgotou as 3 tentativas) | O worker **já publicou `evt.video.failed`**: o vídeo está `FAILED` e o usuário recebeu e-mail. **Não reenvie**: a API ignora `completed` em vídeo `FAILED`. Corrija a causa e reprocesse pela API (`POST /videos/:id/reprocess`) ou peça ao usuário. Depois descarte a cópia (purge abaixo) |
| `scyther-worker.process.dlq` | Log "erro inesperado" ou "mensagem inválida" | Bug ou mensagem fora do contrato. Corrija e publique a versão nova do worker; então reenvie (a mensagem válida volta a ser processada; a inválida volta para a DLQ e deve ser descartada) |
| `scyther-notification.inbox.dlq` | SMTP fora nas 3 tentativas de envio | Confirme que o SMTP voltou (Mailpit: `kubectl -n scyther get pods -l app.kubernetes.io/component=mailpit`) e reenvie. A idempotência evita e-mail duplicado para quem já recebeu |
| `scyther-api.inbox.dlq` | Postgres fora nas 3 tentativas | Confirme o banco e reenvie. `processed_events` impede aplicar o mesmo evento duas vezes |

Reenviar (copia, republica na fila principal e só então remove da DLQ):

```sh
cd scyther-chart
scripts/requeue-dlq.py --user "$RABBITMQ_USER" scyther-notification.inbox.dlq
```

Descartar o que não deve voltar:

```sh
curl -s -u "$RABBITMQ_USER:$RABBITMQ_PASSWORD" -X DELETE http://localhost:15672/api/queues/%2F/scyther-worker.process.dlq/contents
```

## Como verificar

- A DLQ volta a zero (o painel atualiza em até 15 s; a API de gestão em até 5 s).
- Para o worker: log "vídeo processado" com o `videoId`. Para o notification: o e-mail no Mailpit.
- O alerta resolve sozinho depois de 1 min sem mensagens.

## Execução registrada

2026-12-12, `compose.full.yaml`: S3 parado (`docker compose stop s3`), pedido publicado, worker
tentou 3 vezes (imediata, +5 s, +30 s) e mandou a cópia para `scyther-worker.process.dlq`. Com o
S3 de volta, `scripts/requeue-dlq.py scyther-worker.process.dlq` reenviou 1 de 1, o worker logou
"vídeo processado" e a DLQ zerou. Sem a API no ambiente, o reenvio dessa cópia foi só para validar
o script: com a API, o caminho é o reprocessamento da tabela acima.
