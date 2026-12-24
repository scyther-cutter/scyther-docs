# Event Storming

Eventos de domínio do Scyther na linha do tempo, em dois níveis. Serve para conferir se os
[contratos](../contracts/README.md) e a máquina de estados ([UML 7](../diagramas/README.md#7-estados-do-vídeo))
cobrem o processo inteiro.

> **Pendente:** passar o quadro para o Miro/Excalidraw e exportar a imagem para `img/`. A fonte
> abaixo (Mermaid) já segue as cores do Event Storming.

Legenda: 🟧 evento · 🟦 comando · 🟨 agregado · 🟪 política · 🟩 read model · 🟥 hotspot ·
👤 ator · ⬜ sistema externo.

## Big Picture

```mermaid
flowchart LR
    classDef evt fill:#ffb74d,stroke:#e65100,color:#000
    classDef hot fill:#ef9a9a,stroke:#b71c1c,color:#000

    e1["Usuário cadastrado"]:::evt --> e2["Usuário autenticado"]:::evt
    e2 --> e3["Upload iniciado"]:::evt
    e3 --> e4["Upload confirmado<br/>(vídeo enfileirado)"]:::evt
    e3 --> e4b["Upload abandonado"]:::evt
    e4 --> e5["Pedido de processamento publicado"]:::evt
    e5 --> e6["Processamento iniciado"]:::evt
    e6 --> e7["Progresso atualizado"]:::evt
    e6 --> e8["Tentativa falhou"]:::evt
    e8 --> e6
    e7 --> e9["Vídeo concluído"]:::evt
    e8 --> e10["Processamento falhou"]:::evt
    e6 --> e10
    e9 --> e11["Usuário notificado"]:::evt
    e10 --> e11
    e10 --> e12["Reprocessamento pedido"]:::evt
    e9 --> e12
    e12 --> e5
    e9 --> e13["Artefatos expirados"]:::evt
    e10 --> e13
    e9 --> e14["Vídeo excluído"]:::evt

    h1["H1 evento antigo chega<br/>depois de reprocessar"]:::hot -.- e9
    h2["H2 e-mail repetido"]:::hot -.- e11
    h3["H3 excluir durante<br/>o processamento"]:::hot -.- e14
    h4["H4 expira enquanto<br/>está na fila"]:::hot -.- e13
    h5["H5 ninguém sabe do<br/>upload abandonado"]:::hot -.- e4b
```

### Cada evento mapeado

| Evento | Mensagem em `docs/contracts/` | Transição da máquina de estados | Observação |
|---|---|---|---|
| Usuário cadastrado | — | — | Interno da API (tabela `users`); fora dos contratos de mensageria |
| Usuário autenticado | — | — | Interno da API (JWT) |
| Upload iniciado | — | cria em `PENDING_UPLOAD` | `POST /videos` |
| Upload confirmado | linha na outbox com `cmd.video.process` | `PENDING_UPLOAD → QUEUED` | `POST /videos/:id/complete` |
| Upload abandonado | — | `PENDING_UPLOAD → ABANDONED` | Varredura, 24 h ([SLOs](../observability/slos.md)) |
| Pedido de processamento publicado | `cmd.video.process` | — | Relay da outbox, com confirm |
| Processamento iniciado | `evt.video.processing-started` | `QUEUED → PROCESSING` | |
| Progresso atualizado | `progress.v1` (Redis, não RabbitMQ) | — | Efêmero, só para o SSE |
| Tentativa falhou | `cmd.video.process` republicado com `attempt + 1` | — | Interno do worker (filas `.retry.5s`/`.retry.30s`) |
| Vídeo concluído | `evt.video.completed` | `QUEUED/PROCESSING → COMPLETED` | |
| Processamento falhou | `evt.video.failed` | `QUEUED/PROCESSING → FAILED` | Só falha definitiva |
| Usuário notificado | — | — | Interno do notification (e-mail); idempotente por `messageId` |
| Reprocessamento pedido | linha na outbox com `cmd.video.process` | `FAILED/COMPLETED → QUEUED` | `POST /videos/:id/reprocess`, antes de expirar |
| Artefatos expirados | — | `FAILED/COMPLETED → EXPIRED` | Lifecycle do S3 + varredura da API |
| Vídeo excluído | — | remove o vídeo | `DELETE /videos/:id`; recusado com o vídeo ativo |

### Hotspots

| # | Hotspot | Resolução |
|---|---|---|
| H1 | Um `evt.video.completed` atrasado de uma execução anterior chega depois de um reprocessamento | Resolvido no design da API (§8): evento com `execution` diferente da execução atual do vídeo é descartado |
| H2 | O mesmo e-mail enviado duas vezes | Resolvido em parte: idempotência por `messageId` em dois estados no Redis. Resta uma duplicata possível se o processo morrer entre o envio e marcar `sent`; aceita no design do notification |
| H3 | Usuário exclui o vídeo enquanto ele processa | Resolvido no design da API: `DELETE` responde 409 `VIDEO_ACTIVE` em `QUEUED`/`PROCESSING`; evento para vídeo inexistente recebe ack e vai para o log |
| H4 | O original expira (lifecycle do S3) enquanto o pedido espera na fila | Aceito: o worker falha com `SOURCE_NOT_FOUND`, sem retry, e o usuário é avisado. Só acontece com um vídeo na fila por dias, o que a varredura e os alertas impedem |
| H5 | Upload abandonado sem ninguém ser avisado | Aceito: o usuário nunca confirmou o envio, então não há nada a avisar; a varredura limpa em 24 h |

## Process Level: processamento

```mermaid
flowchart LR
    classDef evt fill:#ffb74d,stroke:#e65100,color:#000
    classDef cmd fill:#64b5f6,stroke:#0d47a1,color:#000
    classDef agg fill:#fff176,stroke:#f57f17,color:#000
    classDef pol fill:#ce93d8,stroke:#4a148c,color:#000
    classDef rm fill:#a5d6a7,stroke:#1b5e20,color:#000
    classDef ext fill:#eeeeee,stroke:#424242,color:#000

    user(("👤 Usuário"))
    c1["Confirmar upload"]:::cmd
    a1["Vídeo (API)"]:::agg
    e1["Upload confirmado"]:::evt
    p1["Quando o upload é confirmado,<br/>publicar o pedido (outbox)"]:::pol
    c2["Processar vídeo<br/>(cmd.video.process)"]:::cmd
    w["Worker"]:::agg
    e2["Processamento iniciado"]:::evt
    s3["S3"]:::ext
    ff["ffmpeg"]:::ext
    e3["Tentativa falhou"]:::evt
    p2["Quando a falha é passageira e há<br/>tentativas, agendar nova tentativa"]:::pol
    e4["Vídeo concluído"]:::evt
    e5["Processamento falhou"]:::evt
    p3["Quando o vídeo termina,<br/>aplicar na máquina de estados"]:::pol
    p4["Quando o processamento termina,<br/>notificar o usuário"]:::pol
    c3["Enviar e-mail"]:::cmd
    smtp["SMTP"]:::ext
    r1["Lista de vídeos<br/>(GET /videos)"]:::rm
    r2["Progresso<br/>(Redis → SSE)"]:::rm
    r3["Painel de operação"]:::rm

    user --> c1 --> a1 --> e1 --> p1 --> c2 --> w
    w --> e2
    w <--> s3
    w <--> ff
    w --> e3 --> p2 --> c2
    w --> e4
    w --> e5
    e2 --> p3
    e4 --> p3
    e5 --> p3
    p3 --> r1
    e2 --> r2
    e4 --> p4
    e5 --> p4
    p4 --> c3 --> smtp
    e4 --> r3
    e5 --> r3
    user -.-> r1
    user -.-> r2
```

| Política | Implementada em |
|---|---|
| Quando o upload é confirmado, publicar o pedido | Outbox + relay da API ([ADR 0004](../adr/0004-outbox-transacional-para-publicar-comandos.md)) |
| Quando a falha é passageira e há tentativas, agendar nova tentativa | Consumer do worker → `.retry.5s` / `.retry.30s` ([ADR 0005](../adr/0005-quorum-queues-com-retry-por-filas-de-espera-e-dlq.md)) |
| Quando o vídeo termina, aplicar na máquina de estados | Consumidor do `scyther-api.inbox` ([ADR 0006](../adr/0006-idempotencia-por-message-id-e-chaves-deterministicas.md)) |
| Quando o processamento termina, notificar o usuário | `scyther-notification` ([ADR 0014](../adr/0014-e-mail-via-mailpit-com-smtp-configuravel.md)) |

Nenhum termo novo surgiu: os nomes usados estão no [`GLOSSARY.md`](../../GLOSSARY.md) ou nos
contratos.
