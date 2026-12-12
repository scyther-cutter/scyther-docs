# Sessão do AWS Academy expirada

> Ainda não executado: precisa do Learner Lab. Ao executar, registre os tempos medidos aqui e em
> [aws-academy.md](../infra/aws-academy.md).

## Sintoma

O CI falha no push do ECR ou o `Deploy` falha com credencial expirada; `kubectl` responde
`Unauthorized`; o front ou a API param de responder depois do fim da sessão.

## O que se espera (confirmar na primeira execução)

| Peça | No fim da sessão | Na sessão seguinte |
|---|---|---|
| Credenciais (`AWS_SESSION_TOKEN`) | Expiram | Novas: atualizar os secrets do GitHub e o `~/.aws/credentials` |
| Instâncias EC2 (nós do EKS) | Param | Voltam quando o lab é iniciado; os pods sobem de novo |
| RDS | Para | Volta com o lab; os dados ficam |
| S3 | Continua | — |
| Volumes (RabbitMQ, observabilidade) | Ficam (EBS) | Montados de novo pelos StatefulSets |

O que importa para "nada se perde": pedidos já aceitos estão no RDS (outbox) ou na quorum queue em
disco, então retomam quando o cluster volta.

## Ação

1. Iniciar o lab no Learner Lab e copiar as credenciais de "AWS Details".
2. Atualizar local e no GitHub:

   ```sh
   aws configure set aws_access_key_id <...> && aws configure set aws_secret_access_key <...> \
     && aws configure set aws_session_token <...>
   for repo in scyther-worker scyther-notification scyther-api scyther-web scyther-chart; do
     for s in AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN; do
       gh secret set "$s" -R "scyther-cutter/$repo" --body "${!s}"
     done
   done
   ```

   (Com as três variáveis exportadas no shell antes do laço.)

3. Kubeconfig: `aws eks update-kubeconfig --name scyther`.
4. Conferir: `kubectl -n scyther get pods` até tudo `Running`.
5. Se o cluster não existe mais, recriar pelo `scyther-infra` e rodar o workflow `Deploy` do
   `scyther-chart`.

## Como verificar

`kubectl -n scyther get pods` todo `Running`, o dashboard volta a receber dados e um vídeo de teste
chega a `COMPLETED`.
