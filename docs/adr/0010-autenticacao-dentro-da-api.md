---
status: proposed
---

# Autenticação dentro da scyther-api

Cadastro e login ficam na própria `scyther-api`: senha com argon2id (`Bun.password`), JWT HS256 com expiração de 1 h e sem refresh token (como na ADR 0004 da Fase 4), e rate limit de login por IP/e-mail no Redis. Na Fase 4 a autenticação era uma Lambda atrás do API Gateway. O enunciado só pede usuário e senha, e um serviço a menos libera tempo para os diferenciais.

O navegador guarda o JWT num cookie `HttpOnly` e `SameSite=Strict`, gravado pelo login e apagado por `POST /auth/logout`. O header `Authorization: Bearer` continua aceito, para o k6 e os testes. A primeira versão desta ADR usava só o header e descartava o cookie, porque ele exigia proxy no desenvolvimento e mitigação de CSRF. Em 2026-12-29 isso mudou: o servidor do front passou a repassar `/api` para a API, então os dois ficam na mesma origem em todos os ambientes, e o `SameSite=Strict` cobre o CSRF.

## Alternativas consideradas

- **Lambda + API Gateway (Fase 4)**: mais uma peça para implantar e testar, sem requisito que justifique.
- **Cognito ou provedor externo**: lock-in e configuração no Academy, para um requisito simples.
- **Token em `localStorage` com `Bearer`**: dispensa cookie, mas qualquer XSS lê o token, e download, miniatura e SSE precisam de contorno para mandar o header.

## Consequências

- Sem recuperação de senha, OAuth ou MFA (não-objetivos).
- Sem refresh token, o usuário faz login de novo a cada hora.
- Um XSS não consegue ler o token, e `<a href>`, `<img src>` e `EventSource` funcionam sem código extra para o header. Nenhum token em URL.
- Front e API precisam ficar na mesma origem. Separá-los em domínios diferentes exige rever esta decisão.
- O atributo `Secure` é configurável (`COOKIE_SECURE`), porque o endereço da AWS no Academy é HTTP e o navegador descartaria o cookie. Nesse ambiente, senha e cookie trafegam sem criptografia.
- O logout apaga o cookie, mas não revoga o JWT, que vale até expirar.

Ver §5.7 e §8 do [design](../superpowers/specs/2026-11-18-scyther-hackathon-design.md).
