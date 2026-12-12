# Scyther

Sistema de processamento de vídeos — Hackathon FIAP Pós-Tech, Fase 5.

Recebe vídeos, extrai frames e entrega um `.zip`, reconstruindo o protótipo do enunciado com
arquitetura de microsserviços, mensageria, observabilidade e CI/CD.

## Repositórios

| Repositório | O quê |
|---|---|
| [`scyther-docs`](https://github.com/scyther-cutter/scyther-docs) | Este: design, ADRs, diagramas, contratos, runbooks |
| [`scyther-api`](https://github.com/scyther-cutter/scyther-api) | API em Bun: conta, ciclo de vida do vídeo, outbox, SSE |
| [`scyther-worker`](https://github.com/scyther-cutter/scyther-worker) | Worker em Go: ffmpeg, zip, miniatura, eventos |
| [`scyther-notification`](https://github.com/scyther-cutter/scyther-notification) | E-mail de conclusão e falha |
| [`scyther-chart`](https://github.com/scyther-cutter/scyther-chart) | Chart Helm, ambiente local completo, observabilidade e teste de pico |

## Como rodar

Com os repositórios clonados lado a lado:

```sh
cd scyther-chart
docker compose -f compose.full.yaml up -d --build                       # tudo local
VIDEOS=200 RATE=20 docker compose -f compose.full.yaml --profile carga run --rm carga   # pico
make kind-up                                                            # cluster local com KEDA
```

Detalhes no README do [`scyther-chart`](https://github.com/scyther-cutter/scyther-chart) e no
runbook do [plano B](docs/runbooks/plano-b-compose.md).

## Documentação

- Design: [`docs/superpowers/specs/2026-11-18-scyther-hackathon-design.md`](docs/superpowers/specs/2026-11-18-scyther-hackathon-design.md)
- Design da API: [`docs/superpowers/specs/2026-12-12-scyther-api-design.md`](docs/superpowers/specs/2026-12-12-scyther-api-design.md)
- Design do notifier: [`docs/superpowers/specs/2026-12-06-scyther-notification-design.md`](docs/superpowers/specs/2026-12-06-scyther-notification-design.md)
- Glossário: [`GLOSSARY.md`](GLOSSARY.md)
- Decisões de arquitetura (ADRs): [`docs/adr/`](docs/adr/)
- Diagramas C4: [`docs/diagramas/c4.md`](docs/diagramas/c4.md)
- Diagramas UML: [`docs/diagramas/`](docs/diagramas/)
- Contratos de mensagens (JSON Schema): [`docs/contracts/`](docs/contracts/)
- Enunciado e protótipo de referência: [`_referencia/`](_referencia/)
- Matriz de rastreabilidade (requisito → solução → evidência): [`docs/rastreabilidade.md`](docs/rastreabilidade.md)
- Protótipo vs. Scyther: [`docs/prototipo-vs-scyther.md`](docs/prototipo-vs-scyther.md)
- Modelo de ameaças (STRIDE): [`docs/seguranca/modelo-de-ameacas.md`](docs/seguranca/modelo-de-ameacas.md)
- SLOs, alertas e parâmetros da varredura: [`docs/observabilidade/slos.md`](docs/observabilidade/slos.md)
- Runbooks: [`docs/runbooks/`](docs/runbooks/README.md)
- Limites e custos do AWS Academy: [`docs/infra/aws-academy.md`](docs/infra/aws-academy.md)
- Domain Storytelling: [`docs/dominio/storytelling/`](docs/dominio/storytelling/README.md)
- Event Storming: [`docs/dominio/event-storming.md`](docs/dominio/event-storming.md)
- Roteiro do vídeo: [`docs/roteiro-do-video.md`](docs/roteiro-do-video.md)
