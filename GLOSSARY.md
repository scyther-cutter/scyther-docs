# Scyther

Sistema que recebe vídeos de usuários, extrai frames e entrega um `.zip` com eles.

## Linguagem

### Processamento

**Execução**:
Um processamento do vídeo com um FPS e um formato de frame, identificado pelo `execution` das mensagens: 0 no primeiro, mais 1 a cada reprocessamento. Pedidos repetidos e tentativas fazem parte da mesma execução.
_Evitar_: rodada, versão

**Tentativa**:
Uma passada do worker sobre um mesmo pedido de processamento, contada de 1 a 3 no `attempt` do envelope. Falhas recuperáveis geram nova tentativa automaticamente.
_Evitar_: retry (sozinho), reprocessamento

**Reprocessamento**:
Pedido do usuário para processar de novo um vídeo `FAILED` ou `COMPLETED` que ainda não expirou, opcionalmente com outro FPS ou formato de frame. Inicia uma nova execução, com um novo pedido de processamento e tentativas próprias.
_Evitar_: retry, reenvio

**Pedido de processamento**:
A ordem para o worker extrair os frames de um vídeo, publicada pela API como `cmd.video.process` ao aceitar o upload ou um reprocessamento.
_Evitar_: job, tarefa

**Expiração**:
O momento, sete dias depois do upload do vídeo original, a partir do qual o vídeo não pode mais ser baixado nem reprocessado.
_Evitar_: TTL, validade
