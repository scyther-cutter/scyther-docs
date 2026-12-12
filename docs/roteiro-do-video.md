# Roteiro do vídeo (máximo 10 minutos)

O enunciado pede documentação, arquitetura e o sistema funcionando. Todo cenário abaixo é
reproduzível por script (anti-objetivo do design: nada de demo que depende de sorte). Se o Academy
falhar, o mesmo roteiro roda no [plano B](runbooks/plano-b-compose.md).

## Preparação (antes de gravar)

- [ ] Cluster de pé, `kubectl -n scyther get pods` todo `Running`, KEDA com o `ScaledObject` pronto.
- [ ] `load/sample.mp4` trocado por um vídeo de 1 a 2 minutos (para o pico escalar).
- [ ] Abas abertas: front logado, Grafana no "Scyther — Operação" (últimos 15 min), painel do
      RabbitMQ, Mailpit, Tempo, GitHub (Actions de um serviço e SonarCloud).
- [ ] Um vídeo válido e um arquivo inválido (`.mp4` que não é vídeo) separados.
- [ ] Ensaiado com cronômetro.

## 1. Problema e arquitetura (0:00 – 2:00)

- O protótipo dos investidores e por que ele não serve: síncrono, disco local, sem usuário, tudo
  exposto. Mostrar 3 ou 4 linhas de [protótipo vs. Scyther](prototipo-vs-scyther.md).
- C4 de contêineres ([`diagramas/c4.md`](diagramas/c4.md)): web, API (Bun), worker (Go),
  notification (Bun), RabbitMQ, Redis, PostgreSQL, S3.
- Fluxo principal em uma frase: upload direto no S3 → outbox → fila → worker → eventos → e-mail.
- As decisões que sustentam "não perder nada": outbox, quorum queues com retry e DLQ, idempotência
  ([ADRs](adr/README.md) 0004 a 0006).

## 2. Fluxo do usuário no front (2:00 – 4:00)

- Login. Arrastar dois vídeos, escolher FPS. Barra de upload e depois progresso do processamento
  ao vivo (SSE).
- Lista com miniatura, frames e tamanho do zip; baixar o zip e abrir.
- Mostrar o e-mail de conclusão no Mailpit.

## 3. Pico com KEDA e zero perda (4:00 – 6:00)

```sh
kubectl -n scyther port-forward svc/scyther-rabbitmq 15672:15672 &
cd scyther-chart && docker run --rm --network host -v "$PWD/load:/load:ro" \
  -e MODE=api -e API_URL=https://<host> -e VIDEOS=200 -e RATE=20 grafana/k6:2.4.0 run /load/pico.js
```

- Painel "Pico: fila × workers × concluídos": a fila sobe, o KEDA adiciona workers, a fila esvazia.
- `kubectl -n scyther get pods -l app.kubernetes.io/component=worker -w` em paralelo.
- Final do k6: `solicitados=200 finalizados=200` e o check "zero perda" verde. Estatísticas
  "Solicitados", "Concluídos" e "Falhos" do dashboard batendo.

## 4. Resiliência: kill de pod e falha com e-mail (6:00 – 8:00)

- Durante um pico menor (`VIDEOS=20`), matar um worker no meio:
  `kubectl -n scyther delete pod <worker> --grace-period=0 --force`. Os vídeos dele voltam para a
  fila e outro pod conclui; o k6 continua fechando a conta.
- Enviar o arquivo inválido pelo front: status "Falhou · arquivo inválido", e-mail de falha no
  Mailpit com o motivo, botão de reprocessar.
- Mostrar a DLQ vazia e o alerta configurado (`ScytherMensagensNaDLQ`, com link para o runbook).

## 5. Trace, CI/CD e qualidade (8:00 – 10:00)

- Tempo: um trace único do upload confirmado → API → RabbitMQ → worker (spans "baixar e validar
  vídeo", "extrair frames", "gerar miniatura", "enviar zip") → notification. Do span, pular para os
  logs no Loki.
- GitHub Actions de um serviço: lint, testes com Testcontainers, gate de cobertura (100% no worker),
  contratos, Trivy, push no ECR; workflow `Deploy`.
- SonarCloud com quality gate.
- Fechar com a [matriz de rastreabilidade](rastreabilidade.md): cada requisito do enunciado com sua
  evidência.

## Depois de gravar

- [ ] Conferir duração (≤ 10:00) e áudio.
- [ ] Atualizar a coluna "Evidência" da [rastreabilidade](rastreabilidade.md) com os minutos do vídeo.
