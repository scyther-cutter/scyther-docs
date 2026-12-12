# Domain Storytelling

Histórias do domínio contadas por quem as vive, no formato do Domain Storytelling: **ator** →
**atividade** → **objeto de trabalho**, em frases numeradas. Granularidade *to-be* (como o Scyther
funciona), nível grosso (sem detalhe técnico além do que o usuário percebe).

Termos de [`GLOSSARY.md`](../../../GLOSSARY.md): pedido de processamento, tentativa,
reprocessamento, expiração.

> **Pendente:** modelar estas histórias no [Egon.io](https://egon.io/) e salvar aqui o `.egn` e a
> exportação em SVG. Os diagramas abaixo (Mermaid) são a versão de texto que o Egon vai seguir.

Atores: **Usuário**, **Scyther** (o sistema como um todo, visto de fora), **Worker** (quando a
história precisa separar quem processa), **Equipe de operação**. Objetos de trabalho: vídeo, zip
de frames, miniatura, pedido de processamento, e-mail, lista de vídeos.

## 1. Enviar vídeos e baixar o zip de frames (caminho principal)

```mermaid
flowchart LR
    U(("👤 Usuário"))
    S["🖥️ Scyther"]
    W["⚙️ Worker"]
    V[/"🎞️ vídeos"/]
    P[/"📋 pedido de processamento"/]
    L[/"📃 lista de vídeos"/]
    Z[/"🗜️ zip de frames"/]
    M[/"✉️ e-mail"/]

    U -- "1 escolhe o FPS e envia" --> V
    V -- "2 recebe e transforma em" --> S
    S -- "3 cria um" --> P
    P -- "4 pega e extrai os frames do vídeo em" --> W
    W -- "5 entrega" --> Z
    S -- "6 mostra o progresso na" --> L
    U -- "7 acompanha" --> L
    S -- "8 avisa da conclusão por" --> M
    U -- "9 baixa" --> Z
```

1. O **usuário** escolhe o FPS e o formato do frame e envia um ou mais **vídeos**.
2. O **Scyther** recebe cada vídeo direto no armazenamento e confirma o envio.
3. O **Scyther** cria um **pedido de processamento** para cada vídeo confirmado.
4. O **worker** pega o pedido, valida o vídeo e extrai os frames.
5. O **worker** entrega o **zip de frames** e a **miniatura**.
6. O **Scyther** mostra o status e o progresso de cada vídeo na **lista de vídeos**.
7. O **usuário** acompanha a lista ao vivo.
8. O **Scyther** avisa por **e-mail** que os frames estão prontos.
9. O **usuário** baixa o **zip de frames**.

## 2. Vídeo inválido: falha, e-mail e reprocessamento

```mermaid
flowchart LR
    U(("👤 Usuário"))
    S["🖥️ Scyther"]
    W["⚙️ Worker"]
    V[/"🎞️ vídeo"/]
    P[/"📋 pedido de processamento"/]
    M[/"✉️ e-mail de falha"/]
    L[/"📃 lista de vídeos"/]

    U -- "1 envia" --> V
    S -- "2 cria um" --> P
    W -- "3 tenta processar e recusa o" --> V
    S -- "4 marca como falho na" --> L
    S -- "5 manda" --> M
    U -- "6 lê o motivo no" --> M
    U -- "7 pede o reprocessamento (ou envia outro) na" --> L
    S -- "8 cria um novo" --> P
```

1. O **usuário** envia um **vídeo** (por exemplo, um arquivo que não é vídeo ou longo demais).
2. O **Scyther** cria o **pedido de processamento**.
3. O **worker** verifica o arquivo e recusa o vídeo, sem novas tentativas, porque o erro é do
   arquivo. Se o erro for passageiro (armazenamento, ffmpeg), faz até 3 **tentativas** antes de
   desistir.
4. O **Scyther** marca o vídeo como falho na **lista de vídeos**, com o motivo.
5. O **Scyther** manda um **e-mail de falha** com o motivo em linguagem do usuário e o próximo passo.
6. O **usuário** lê o motivo.
7. Se a falha foi passageira, o **usuário** pede o **reprocessamento** (pode trocar FPS e
   formato); se o arquivo era ruim, envia outro.
8. O **Scyther** cria um novo **pedido de processamento**, com tentativas próprias.

## 3. Pico de envios: os pedidos esperam e nada se perde

```mermaid
flowchart LR
    U(("👥 Muitos usuários"))
    S["🖥️ Scyther"]
    F[/"📥 fila de pedidos"/]
    W["⚙️ Workers"]
    O(("🛠️ Equipe de operação"))
    D[/"📊 painel de operação"/]

    U -- "1 enviam ao mesmo tempo" --> S
    S -- "2 guarda cada pedido na" --> F
    W -- "3 aumentam de número conforme a" --> F
    W -- "4 esvaziam a" --> F
    O -- "5 confere solicitados = concluídos + falhos no" --> D
```

1. **Muitos usuários** enviam vídeos ao mesmo tempo.
2. O **Scyther** aceita cada envio rápido e guarda o pedido na **fila**; nenhum pedido aceito se
   perde, mesmo se a fila estiver fora por um momento (o pedido espera para ser publicado).
3. Os **workers** aumentam de número conforme a fila cresce.
4. Os **workers** esvaziam a fila; quem cai no meio devolve o pedido para outro concluir.
5. A **equipe de operação** confere no **painel** que todo pedido aceito terminou concluído ou falho.

## 4. Expiração dos artefatos depois de 7 dias

```mermaid
flowchart LR
    U(("👤 Usuário"))
    S["🖥️ Scyther"]
    A[/"🗂️ vídeo original, zip e miniatura"/]
    L[/"📃 lista de vídeos"/]

    S -- "1 guarda por 7 dias" --> A
    U -- "2 pode baixar ou reprocessar enquanto existem os" --> A
    S -- "3 apaga ao fim do prazo os" --> A
    S -- "4 marca como expirado na" --> L
    U -- "5 vê que precisa enviar de novo na" --> L
```

1. O **Scyther** guarda o vídeo original, o zip e a miniatura por 7 dias a partir do envio.
2. Enquanto isso, o **usuário** pode baixar o zip e pedir **reprocessamento**.
3. Ao fim do prazo, o **Scyther** apaga os arquivos (**expiração**).
4. O **Scyther** marca o vídeo como expirado na **lista de vídeos**.
5. O **usuário** vê que, para ter os frames de novo, precisa enviar o vídeo outra vez.

## Divergências encontradas

- **Excluir vídeo** não aparece em nenhuma história, mas está no design (`DELETE /videos/:id`). Não
  é divergência, é um caso de uso sem história própria; fica de fora por ser simples.
- **Vídeo abandonado** (upload iniciado e nunca confirmado) não tem ator que perceba: o usuário não é
  avisado. Coerente com o design (a varredura marca `ABANDONED` em silêncio); registrado no
  [Event Storming](../event-storming.md) como hotspot resolvido.
