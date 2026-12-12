---
status: proposed
---

# Confiança na rede interna do cluster

As mensagens do RabbitMQ não são assinadas, e Redis e RabbitMQ aceitam qualquer cliente que tenha a
senha e alcance a rede do cluster. O worker processa qualquer `cmd.video.process` que passe no JSON
Schema, e a API aplica qualquer `evt.video.*` válido.

Assinar mensagens (HMAC no envelope) ou usar mTLS entre serviços protegeria contra um serviço
comprometido dentro do cluster, mas dobra o trabalho de contrato nos dois lados (Bun e Go) e a
gestão de chaves, sem um cenário de ameaça que o hackathon precise demonstrar. O tráfego externo só
entra pelo ingress, autenticado por JWT.

## Consequências

- Um pod comprometido dentro do cluster consegue publicar pedidos e eventos falsos. Aceito.
- O JSON Schema continua sendo a primeira barreira: chaves do S3 só no formato
  `uploads/{uuid}/{uuid}/source`, sem caminho vindo do cliente.
- Se o CNI do EKS suportar, uma NetworkPolicy restringe o acesso ao RabbitMQ, ao Redis e ao
  Postgres aos pods do Scyther. É a forma barata de reduzir o risco sem mudar os contratos.

Ver o [modelo de ameaças](../seguranca/modelo-de-ameacas.md).
