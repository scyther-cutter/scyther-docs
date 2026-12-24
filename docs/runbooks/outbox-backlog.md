# Outbox pendente

> Ainda não executado. O alerta só dispara quando a API expuser a métrica
> `scyther_api_outbox_oldest_pending_seconds` (issue #31). Até lá, comece pela consulta do passo 1.

## Sintoma

Alerta `ScytherOutboxPendente`: a linha mais antiga da outbox espera publicação há mais de 2 min.
Vídeos ficam em `QUEUED` sem chegar ao worker; o painel "Na fila agora" não sobe.

## Como confirmar

1. Linhas pendentes:

   ```sql
   SELECT count(*), min(created_at) AS mais_antiga FROM outbox WHERE published_at IS NULL;
   ```

2. RabbitMQ de pé?

   ```sh
   kubectl -n scyther get pods scyther-rabbitmq-0
   kubectl -n scyther exec scyther-rabbitmq-0 -- rabbitmq-diagnostics -q check_port_connectivity
   ```

3. Logs do relay: `{service="api"} |= "Outbox"` (o Loki diferencia maiúsculas). `Outbox messages not
   published` e `Outbox relay failed` trazem o erro; `RabbitMQ connection failed` mostra a conexão que caiu
   e só aparece com `|= "RabbitMQ"`.

## Ação

| Achado | Ação |
|---|---|
| RabbitMQ fora | Nada se perde: os pedidos estão na outbox. Recupere o broker (`kubectl -n scyther delete pod scyther-rabbitmq-0` se travado; o StatefulSet recria com o volume). O relay publica o atraso sozinho |
| RabbitMQ de pé, relay com erro de conexão | `kubectl -n scyther rollout restart deploy/scyther-api` |
| Disco do RabbitMQ cheio (alarme de recurso bloqueia publishers) | `kubectl -n scyther exec scyther-rabbitmq-0 -- rabbitmq-diagnostics alarms`; aumente `rabbitmq.persistence.size` ou esvazie DLQs ([dlq.md](dlq.md)) |

## Como verificar

`count(*)` da consulta volta a zero, o alerta resolve e o painel "Na fila agora" mostra os pedidos
chegando.
