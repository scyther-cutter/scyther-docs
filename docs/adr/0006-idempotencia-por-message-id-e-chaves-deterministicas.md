---
status: accepted
---

# Idempotência por messageId e chaves determinísticas

Com outbox, redelivery e retry, toda mensagem pode chegar mais de uma vez ou fora de ordem. Cada consumidor é idempotente:

- **Worker**: as chaves de saída no S3 são determinísticas (`outputs/{userId}/{videoId}/{execution}/frames.zip`, `thumb.jpg`). O `execution` identifica a execução do vídeo: é 0 no primeiro processamento e sobe a cada reprocessamento. Processar de novo a mesma execução sobrescreve o mesmo resultado, porque o FPS e o formato não mudam dentro dela.
- **API**: grava o `messageId` em `processed_events` na mesma transação da mudança de status e aplica a máquina de estados, que ignora (e registra em log) transições inválidas e eventos de outra execução. O worker repete nos eventos o `execution` do pedido. Por exemplo, `processing-started` depois de `COMPLETED` não faz o status regredir.
- **Notifier**: não tem banco, então usa `SET NX` com TTL no Redis por `messageId`, para não enviar o mesmo e-mail duas vezes.

## Alternativas consideradas

- **As mesmas chaves para todas as execuções** (a decisão original): um pedido repetido da execução anterior que rodasse depois do reprocessamento sobrescreveria o zip novo com o FPS antigo, mesmo com os eventos dele descartados.
- **Só o horário para reconhecer a execução anterior**: não pega esse mesmo caso, porque os eventos do pedido repetido ocorrem depois do reprocessamento, e depende dos relógios sincronizados.
- **O worker perguntar à API qual é a execução atual**: cria uma dependência síncrona entre os serviços e ainda deixa uma janela entre a consulta e a gravação.

## Consequências

- Todo envelope de mensagem leva `messageId` (UUID) e `correlationId` (= `videoId`).
- Reprocessar um vídeo (retry do usuário ou outro FPS) gera mensagens novas com `messageId` novo e `execution` seguinte, com chaves de saída próprias. Uma nova tentativa do worker e um pedido refeito pela varredura mantêm o `execution`.
- Os arquivos de uma execução anterior ocupam o S3 até o lifecycle apagá-los (ADR [0009](0009-expiracao-por-lifecycle-do-s3.md)) ou o vídeo ser excluído. A exclusão apaga os arquivos de todas as execuções.
- Mensagens sem `execution`, de antes de o campo existir, usam as chaves antigas (`outputs/{userId}/{videoId}/frames.zip`, `thumb.jpg`), e a API as compara pelo `occurredAt`. Para elas, o pedido repetido que roda depois de um reprocessamento ainda pode ser aceito. Para o caso não atingir pedidos novos, publique o worker antes da API.

Ver §5.3 e §5.5 do [design](../superpowers/specs/2026-11-18-scyther-hackathon-design.md).
