# Limites e custos do AWS Academy

Complementa a [ADR 0013](../adr/0013-implantacao-moldada-pelo-aws-academy.md) com os números reais
do Learner Lab. **Status: a medir.** Nenhum valor abaixo foi medido ainda; cada linha traz o
comando que mede. Ao medir, preencha a coluna, coloque a data e atualize a ADR 0013 (status e plano
B escolhido) e os values do chart.

## Cotas

| Recurso | Valor medido | Data | Como medir |
|---|---|---|---|
| vCPUs On-Demand (instâncias padrão) | a medir | — | `aws service-quotas get-service-quota --service-code ec2 --quota-code L-1216C47A` |
| Tipos de instância permitidos | a medir | — | Tentar criar o node group com `t3.large`/`t3.xlarge`/`c5.xlarge`; o Learner Lab recusa os não permitidos |
| Nós no node group do EKS | a medir | — | Escalar o node group até falhar: `aws eks update-nodegroup-config --scaling-config minSize=2,maxSize=N,desiredSize=N` |
| RDS (classes permitidas, armazenamento) | a medir | — | `aws rds describe-orderable-db-instance-options --engine postgres --query 'OrderableDBInstanceOptions[].DBInstanceClass' --output text \| tr '\t' '\n' \| sort -u` |
| Load balancers | a medir | — | `aws service-quotas list-service-quotas --service-code elasticloadbalancing` |
| Elastic IPs | a medir | — | `aws service-quotas get-service-quota --service-code ec2 --quota-code L-0263D0A3` |
| Buckets S3 | a medir | — | `aws service-quotas list-service-quotas --service-code s3` |

## Sessão

| Pergunta | Resposta medida | Data |
|---|---|---|
| Duração da sessão | a medir | — |
| O que para no fim da sessão (EC2, RDS, EKS control plane) | a medir | — |
| O que se perde (volumes EBS, IPs, dados do RDS) | a medir | — |
| Tempo até o cluster voltar a atender depois de iniciar o lab | a medir | — |
| O Cluster Autoscaler funciona com a `LabRole`? | a medir | — |

O procedimento de retomada está no runbook [Sessão do AWS Academy expirada](../runbooks/sessao-academy.md).

## Custo

| Item | Custo por hora | Fonte |
|---|---|---|
| Control plane do EKS | a medir | Painel de créditos do Learner Lab antes/depois de 1 h |
| Node group (N × tipo) | a medir | idem |
| RDS | a medir | idem |
| Load balancer do ingress | a medir | idem |
| **Ambiente completo** | a medir | idem |
| Crédito restante para ensaios e gravação | a medir | Painel do Learner Lab |

## Dimensionamento atual (a validar com as cotas)

O [`scyther-infra`](https://github.com/scyther-cutter/scyther-infra) cria, por padrão, um node
group `t3.large` com 2 a 4 nós (3 no início), RDS `db.t3.micro` e um NLB para o ingress. O teto
do KEDA no values gerado é 4 réplicas. Ao medir as cotas, ajuste `node_instance_type`,
`node_min`/`node_desired`/`node_max` e `worker_max_replicas` no Terraform.

Valores de `scyther-chart/charts/scyther/values.yaml` hoje:

| Componente | Requests | Limits | Réplicas |
|---|---|---|---|
| Worker | 1 vCPU, 512 Mi, 1 Gi de disco efêmero | 2 vCPU, 1.5 Gi; `emptyDir` 6 Gi | 1 a 6 (KEDA, 2 mensagens por réplica) |
| API | 100m, 128 Mi | 256 Mi | 2 a 4 (HPA) |
| Notification | 50m, 96 Mi | 192 Mi | 1 a 3 (HPA) |
| Web | 20m, 32 Mi | 64 Mi | 1 |
| RabbitMQ | 200m, 512 Mi | 1 Gi | 1 |
| Redis, Mailpit | 50m/20m | 256 Mi/128 Mi | 1 |
| Observabilidade (Prometheus, Loki, Tempo, Grafana, Alloy, kube-state-metrics) | ~400m, ~1.2 Gi | ~3.3 Gi | 1 cada |

Soma com o worker no máximo: ~7 vCPU de requests (6 deles do worker), mais o que o `kube-system`
reserva em cada nó. Não cabe em 2 nós `t3.xlarge` (8 vCPU no total, menos o alocável); precisa de 3
nós de 4 vCPU, por exemplo. Se a cota não comportar, reduza `worker.autoscaling.maxReplicas`
ou `worker.resources.requests.cpu` e registre aqui a conta que fecha.

Referência de desempenho (kind, 2026-12-12): cerca de 35 s por vídeo de 2 min em 720p por slot,
com limite de 1 vCPU por pod e 2 slots ([SLOs](../observabilidade/slos.md)).
