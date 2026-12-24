# Contratos de mensagens — Scyther

Contratos das mensagens trocadas entre os serviços, em JSON Schema (draft 2020-12). Bun e Go validam contra **estes mesmos arquivos** nos testes de contrato. Não há tipos compartilhados entre as linguagens (ADR [0001](../adr/0001-worker-em-go-api-e-notifier-em-bun.md)), então este diretório é a fonte da verdade.

## Mensagens

Todas passam pela exchange `scyther.events` (topic, durável). A topologia completa está no [diagrama 11](../diagramas/README.md#11-topologia-do-rabbitmq).

| Routing key | Schema | Produtor | Consumidores (fila) | Exemplo |
|---|---|---|---|---|
| `cmd.video.process` | [v1](cmd.video.process.v1.schema.json) | scyther-api (outbox relay) | scyther-worker (`scyther-worker.process`) | [json](examples/cmd.video.process.json) |
| `evt.video.processing-started` | [v1](evt.video.processing-started.v1.schema.json) | scyther-worker | scyther-api (`scyther-api.inbox`) | [json](examples/evt.video.processing-started.json) |
| `evt.video.completed` | [v1](evt.video.completed.v1.schema.json) | scyther-worker | scyther-api, scyther-notification (`scyther-notification.inbox`) | [json](examples/evt.video.completed.json) |
| `evt.video.failed` | [v1](evt.video.failed.v1.schema.json) | scyther-worker | scyther-api, scyther-notification | [json](examples/evt.video.failed.json) |

Fora do RabbitMQ, o progresso vai pelo Redis (ADR [0008](../adr/0008-progresso-em-tempo-real-via-sse-e-redis-pub-sub.md)):

| Canal / chave | Schema | Produtor | Consumidor | Exemplo |
|---|---|---|---|---|
| `PUBLISH video:{videoId}:progress` e `SET video:{videoId}:progress` (com TTL) | [v1](progress.v1.schema.json) | scyther-worker (no máximo 1×/s) | scyther-api (repassa no SSE) | [json](examples/progress.json) |

## Envelope

Toda mensagem do RabbitMQ segue o [envelope](envelope.schema.json):

| Campo | Significado |
|---|---|
| `messageId` | UUID único. Chave de idempotência (ADR [0006](../adr/0006-idempotencia-por-message-id-e-chaves-deterministicas.md)). |
| `type` | A routing key. |
| `version` | Versão do contrato do `payload`. |
| `occurredAt` | Quando o fato aconteceu (UTC), não quando foi publicado. |
| `correlationId` | Sempre o `videoId`. |
| `attempt` | Tentativa de processamento do worker (1 a 3). Os outros consumidores não a usam para os próprios retries. |
| `payload` | Conteúdo específico do tipo. |

Os tipos compartilhados (`videoId`, `fps`, chaves do S3, códigos de erro) ficam em [`defs.schema.json`](defs.schema.json).

### Propriedades e headers AMQP

| AMQP | Valor |
|---|---|
| `content_type` | `application/json` |
| `delivery_mode` | `2` (persistente) |
| `message_id` | igual a `messageId` |
| `type` | igual a `type` |
| `correlation_id` | igual a `correlationId` |
| header `traceparent` | contexto W3C do trace (obrigatório) |
| header `tracestate` | opcional |

O RabbitMQ acrescenta `x-death` quando a mensagem passa pelas filas de retry. Ninguém decide a próxima tentativa pelo `x-death`.

O `attempt` do envelope pertence ao worker: conta as tentativas de **processamento** do vídeo. Um consumidor de eventos que tem retry próprio conta as próprias tentativas num header AMQP e republica o corpo intacto, mantendo o `messageId` (a chave de idempotência). Se usasse o `attempt`, um `evt.video.failed` que chega com `attempt: 3` ficaria sem nenhuma tentativa. O scyther-notification usa o header `x-notification-attempt` (ausente = 1).

## Execução

O `execution` do `payload` diz a que execução do vídeo a mensagem pertence: 0 no primeiro processamento, mais 1 a cada reprocessamento. A API o envia no `cmd.video.process`, e o worker o repete em todos os `evt.video.*` e o usa nas chaves de saída (ADR [0006](../adr/0006-idempotencia-por-message-id-e-chaves-deterministicas.md)). Um pedido refeito pela varredura e uma nova tentativa do worker mantêm o valor. Não confunda com o `attempt`, que conta as tentativas dentro de um pedido.

O campo é opcional no schema, porque foi acrescentado sem mudar a `version`, mas os produtores atuais sempre o enviam. O worker só o omite se o pedido veio sem ele. Pelo mesmo motivo, `zipKey` e `thumbnailKey` aceitam a chave com e sem a pasta da execução.

## Por que os eventos repetem dados do pedido

`evt.video.completed` e `evt.video.failed` levam `userEmail` e `originalFilename` de novo. O notifier não tem banco nem consulta a API (ADR [0002](../adr/0002-um-repositorio-por-componente-e-dono-unico-dos-dados.md)), então tudo de que o e-mail precisa tem de estar na mensagem. O worker copia esses campos do `cmd.video.process` que recebeu.

## Códigos de erro

`errorCode` em `evt.video.failed`:

| Código | Causa | Retry automático |
|---|---|---|
| `INVALID_MEDIA` | ffprobe não reconhece o arquivo como vídeo | não, falha na hora |
| `TOO_LONG` | duração acima do limite (padrão 30 min) | não, falha na hora |
| `TOO_LARGE` | tamanho acima do limite (padrão 2 GB), se escapar da checagem da API | não, falha na hora |
| `SOURCE_NOT_FOUND` | o vídeo original não existe mais no S3 (apagado ou expirado pelo lifecycle) | não, falha na hora |
| `FFMPEG_ERROR` | ffmpeg terminou com erro durante a extração | sim, até 3 tentativas |
| `STORAGE_ERROR` | falha ao ler ou gravar no S3 | sim, até 3 tentativas |

Um erro inesperado fora desta lista não gera `evt.video.failed`: a mensagem vai para a DLQ e dispara alerta (ADR [0005](../adr/0005-quorum-queues-com-retry-por-filas-de-espera-e-dlq.md)).

## Regras de evolução

- **Mudança aditiva** (campo novo opcional, valor novo de enum que os consumidores já tratam): atualize o schema mantendo a `version`. Primeiro os consumidores, depois o produtor.
- **Mudança incompatível** (remover ou renomear campo, mudar tipo, tornar obrigatório): crie `*.v2.schema.json`. O produtor passa a publicar v2 só depois que todos os consumidores aceitam v1 e v2.
- Os schemas são estritos (`additionalProperties: false`) para pegar erro de digitação nos testes do **produtor**. Em tempo de execução, o **consumidor** ignora campos desconhecidos em vez de rejeitar a mensagem.

## Testes de contrato

- **Produtor** (api para `cmd`, worker para `evt.*` e progresso): toda mensagem que o código monta é validada contra o schema antes do teste passar.
- **Consumidor**: os arquivos de `examples/` são desserializados e tratados pelo handler real. Os exemplos também precisam passar no próprio schema.
- Bun: Ajv (draft 2020-12, com `ajv-formats`). Go: `github.com/santhosh-tekuri/jsonschema`. Os dois resolvem os `$ref` relativos entre arquivos deste diretório.
