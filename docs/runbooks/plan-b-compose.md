# Plano B: demo no compose local

Quando o Academy falha no dia da gravação, a demo inteira roda na máquina com o
`compose.full.yaml` do `scyther-chart`: mesma topologia, mesmos alertas, mesmo dashboard.

## Pré-requisitos

Docker com ~8 GB de memória livre e os repositórios lado a lado:

```sh
mkdir scyther && cd scyther
for repo in scyther-chart scyther-worker scyther-notification scyther-api scyther-web; do
  gh repo clone "scyther-cutter/$repo"
done
cd scyther-chart
```

## Subir

```sh
docker compose -f compose.full.yaml up -d --build --scale worker=2
# com API e front, quando existirem:
docker compose -f compose.full.yaml --profile api --profile web up -d --build --scale worker=2
```

| O quê | Onde |
|---|---|
| Grafana, dashboard "Scyther — Operations" | http://localhost:3001 (`admin` / `scyther`) |
| RabbitMQ | http://localhost:15672 (`scyther` / `scyther`) |
| E-mails | http://localhost:8025 |
| Prometheus | http://localhost:9090 |

## Cenários da demo

- **Pico com zero perda:**
  `VIDEOS=200 RATE=20 docker compose -f compose.full.yaml --profile carga run --rm carga`.
  O teste termina com `solicitados=200 finalizados=200`.
- **Escalar workers:** no compose não há KEDA. Mostre `--scale worker=4` durante o pico; o painel
  "workers" acompanha.
- **Matar um worker no meio:** `docker kill scyther-worker-1` durante o pico. A mensagem sem ack
  volta para a fila e outro worker conclui; o k6 continua fechando a conta.
- **Falha e e-mail:** pare o S3 (`docker compose -f compose.full.yaml stop s3`), publique um pedido
  e mostre as tentativas, a DLQ ([dlq.md](dlq.md)) e o e-mail de falha no Mailpit.

## Como verificar

`docker compose -f compose.full.yaml ps` com todos `running`, o k6 passando e o dashboard com dados.

## Execução registrada

2026-12-12: stack completa (infra, worker ×2, notification, Alloy, Prometheus, Loki, Tempo,
Grafana) e `VIDEOS=40 RATE=20 ... run --rm carga` com 40/40 finalizados. Com o vídeo de 2 min, 4
pedidos e 2 workers, `docker kill scyther-worker-1` 8 s depois de publicar: os 4 vídeos
concluíram (as mensagens sem ack do worker morto voltaram para a fila). Prometheus com alvos
`up`, logs no Loki com o label `service` e traces worker → notification no Tempo.

Para limpar: `docker compose -f compose.full.yaml --profile carga down -v` (com o perfil, para
remover também os contêineres da carga; senão o próximo `run` falha com "network not found").
