# scyther-web — Design

- Data: 2026-12-29
- Status: aprovado, a implementar
- Design-mãe: [2026-11-18-scyther-hackathon-design.md](2026-11-18-scyther-hackathon-design.md) §5.9
- API: [2026-12-12-scyther-api-design.md](2026-12-12-scyther-api-design.md)
- Plano: [2026-12-29-scyther-web.md](../plans/2026-12-29-scyther-web.md)
- Telas: projeto [Scyther no MagicPath](https://www.magicpath.ai/files/488813130575659008), versão 2

## 1. Intenção

O `scyther-web` é a única interface do usuário: criar conta, entrar, enviar vídeos direto ao S3,
acompanhar o processamento ao vivo e baixar os frames. O scaffold (React 19, Vite, TanStack Query, CI
e imagem nginx) já está na `main`. Este documento registra o resto e as decisões do grilling de
2026-12-29, inclusive o que é acrescentado na API e muda no chart.

## 2. Objetivos, não-objetivos, anti-objetivos

**Objetivos**

- Caminho principal inteiro pelo navegador, como no [roteiro do vídeo](../../video-script.md):
  entrar, enviar dois vídeos, ver o progresso, baixar o `.zip`.
- As quatro telas do design, em modo claro e escuro, com os estados de erro.
- Upload que sobrevive a rede lenta, a queda de conexão e ao fim da sessão, com a aba aberta.

**Não-objetivos**

- Retomar um envio depois de fechar ou recarregar a página.
- Miniatura de vídeo ainda em processamento vinda do servidor (issue opcional).
- Trace a partir do navegador: ele começa na API.
- Recuperação de senha, edição de conta, renovação da sessão sem novo login.

**Anti-objetivos (falharia mesmo funcionando)**

- Mostrar "Enviando" num vídeo que ninguém está transmitindo.
- Um envio de uma pessoa ser confirmado na sessão de outra.
- Token de acesso legível por JavaScript ou presente em URL.

## 3. Telas e rotas

| Rota | Tela | Acesso |
|---|---|---|
| `/login` | Entrar | Só sem sessão |
| `/register` | Criar conta | Só sem sessão |
| `/` | Painel de vídeos | Com sessão |
| `/videos/:id` | Painel com o detalhe do vídeo aberto | Com sessão |

- `/videos/:id` é o link que o e-mail do `scyther-notification` já usa. Hoje ele cai na
  API; com o prefixo da §4.1, passa a abrir o front.
- Sem sessão, as rotas protegidas levam a `/login?redirect=<caminho>`, e o login volta para lá. O
  `redirect` só aceita caminho interno: começa com `/`, e não com `//` nem `/\`.
- Vídeo inexistente ou de outra pessoa em `/videos/:id` mostra "Vídeo não encontrado" com volta ao painel.
- Depois do cadastro, a pessoa vai para `/login` com o aviso "Conta criada".

## 4. Integração com a API

Na `scyther-api` só entram acréscimos: cookie e logout (§4.2), renovação de URLs (§4.3) e nome do arquivo
(§4.4). Nenhuma rota existente muda de caminho. Nesta seção, as rotas são as da API; no resto do
documento, `/api/...` é o caminho visto pelo navegador.

### 4.1 Prefixo `/api`, só no front

As rotas do front e da API colidem em `/videos`. Quem resolve é o front: o navegador chama `/api/...`, e
o servidor do `scyther-web` remove o prefixo e repassa para a API. **As rotas da `scyther-api` não mudam.**

| Onde | O que faz |
|---|---|
| nginx da imagem do `scyther-web` | Repassa `/api/auth`, `/api/me` e `/api/videos` para `API_URL`, sem o prefixo. Outro caminho sob `/api` responde 404, para `/metrics` e `/ready` não ficarem públicos |
| Vite, no desenvolvimento | O mesmo, no `server.proxy` com `rewrite` |
| Ingress | Manda tudo para o front (`api.ingressPaths: []`). A API deixa de ser exposta direto |
| Chart, `web` | `API_URL` com o endereço interno da API, `emptyDir` em `/etc/nginx/conf.d` (a raiz é somente leitura) e 2 réplicas, porque todo o tráfego da API passa por ele |
| Compose, perfil `web` | `API_URL=http://api:3000` |

- A configuração é um template (`/etc/nginx/templates`), que a imagem do nginx preenche com `API_URL` ao subir.
- O nginx repassa o `X-Forwarded-For` do ingress **sem acrescentar um salto**, porque o rate limit do
  login usa o último IP da lista. Sem o header, como no compose, manda o IP da conexão.
- O SSE não precisa de ajuste: a API já responde `X-Accel-Buffering: no`, e o heartbeat de 15 s fica
  abaixo do timeout de 60 s do nginx.
- Swagger e k6 falam com a API direto (`localhost:3000`, ou `port-forward` no cluster). Para o k6 passar
  pelo endereço público, `API_URL` termina em `/api`, sem mudar o script.

### 4.2 Sessão em cookie

Decisão e alternativas na [ADR 0010](../../adr/0010-authentication-inside-the-api.md).

- `POST /auth/login` continua devolvendo `{ token, expiresAt }` e também grava `scyther_session`:
  `HttpOnly`, `SameSite=Strict`, `Path=/`, `Max-Age` igual a `JWT_TTL_SECONDS`. O front ignora o `token`.
- `COOKIE_SECURE` (padrão `true`) controla o atributo `Secure`. Fica `false` no compose e enquanto o
  endereço da AWS for HTTP.
- `POST /auth/logout` responde 204 e apaga o cookie, com ou sem sessão válida.
- O guard aceita `Authorization: Bearer` ou o cookie. Se o header veio, só ele vale: um Bearer
  inválido responde 401 mesmo com cookie bom.

### 4.3 Renovação das URLs de upload

`POST /videos/:id/parts` com `{ "partNumbers": [3, 4] }` responde
`200 { partSize, parts: [{ partNumber, url }] }`, com URLs novas de 15 min para o mesmo multipart.

| Caso | Resposta |
|---|---|
| Vídeo inexistente ou de outra pessoa | 404 `VIDEO_NOT_FOUND` |
| Vídeo fora de `PENDING_UPLOAD` | 409 `UPLOAD_EXPIRED` |
| Lista vazia, número repetido ou além da última parte | 422 `VALIDATION_ERROR` |

### 4.4 Nome do arquivo no download

`/download` e `/thumbnail` continuam em 302: com o cookie, `<a href>` e `<img src>` funcionam. A URL
do zip passa a ser assinada com `Content-Disposition: attachment` e o nome do vídeo com a extensão
trocada por `.zip`, com `filename*` em UTF-8 para acentos. Sem isso, todo download se chama `frames.zip`.

## 5. Estrutura do código

```
src/
  main.tsx  router.tsx
  api/        cliente, erros e tipos gerados do OpenAPI
  auth/       telas de conta, sessão
  videos/     lista, detalhe, ações, tempo real
  uploads/    gerenciador de envios
  ui/         botão, campo, diálogo, selo, progresso, tema
  assets/     arte e logo
```

- **TanStack Router** com rotas declaradas em código, **TanStack Query** para tudo que vem da API,
  **Tailwind 4** e `lucide-react`.
- **Tipos da API**: `openapi-typescript` gera `src/api/schema.d.ts` a partir do `/docs/json` da API, e o
  `openapi-fetch` os usa com `/api` como base. `bun run sync-api` regenera o arquivo, que é versionado. O CI não confere se
  está em dia, porque precisaria da API no ar.
- **Fontes** Sora e Inter servidas pelo app (`@fontsource-variable`), sem Google Fonts.
- O código do protótipo é a base do visual, quebrado em componentes. `samples`, `step` e os
  `setTimeout` que simulam a API não entram.
- Não usar `crypto.randomUUID`: ele só existe em contexto seguro, e o endereço da AWS é HTTP.

## 6. Sessão

- Quem está logado é a resposta de `GET /api/me`. O front não guarda token nem data de expiração.
- Qualquer 401 fora do login encerra a sessão: limpa os dados em cache e mostra `/login` com "Sua
  sessão expirou", **sem recarregar a página**.
- **Envio em andamento quando a sessão vence**: as partes seguem para o S3, porque as URLs não dependem
  da sessão. O que depende da API (confirmar, renovar URLs) espera o login.
  - A mesma pessoa entra: as pendências continuam sozinhas.
  - Outra pessoa entra: os envios são descartados antes de qualquer chamada. A comparação é pelo `id` do `/me`.
- **Sair** com envio em andamento pede confirmação e descarta os envios.
- **Login**: 401 mostra "E-mail ou senha incorretos". 429 bloqueia o botão e conta os segundos do
  `Retry-After`.
- **Cadastro**: 409 mostra o erro no campo de e-mail, com atalho para entrar. Nome (1 a 100) e senha
  (8 a 72) são validados antes de enviar, porque o 422 da API não diz qual campo falhou.

## 7. Lista e detalhe

- `GET /api/videos` em páginas de 20, com "Carregar mais" (`nextCursor`) e filtro por status.
- O detalhe abre sobre o painel e usa `GET /api/videos/:id`, porque o vídeo do link pode não estar nas
  páginas carregadas.
- Rótulos por status:

  | Situação | Rótulo | Ações |
  |---|---|---|
  | Envio em andamento, esperando a vez | Aguardando envio | Cancelar |
  | Envio em andamento, transmitindo | Enviando, com barra | Cancelar |
  | Envio em andamento, sem rede | Pausado até a conexão voltar | Cancelar |
  | Envio em andamento, tentativas esgotadas | Falha no envio | Tentar de novo, Cancelar |
  | Envio interrompido | Envio interrompido: "Envio não está nesta aba. Se você fechou a página, mande o arquivo de novo." | Excluir |
  | `QUEUED` | Na fila | nenhuma |
  | `PROCESSING` | Processando, com barra | nenhuma |
  | `COMPLETED` | Concluído | Baixar, Reprocessar, Excluir |
  | `FAILED` | Falhou, com a mensagem da API | Reprocessar (menos `SIZE_MISMATCH`), Excluir |
  | `EXPIRED` | Expirado | Excluir |
  | `ABANDONED` | Envio não concluído | Excluir |

  "Envio em andamento" e "envio interrompido" estão no [GLOSSARY](../../../GLOSSARY.md).
- Baixar e Reprocessar somem quando `expiresAt` passa, mesmo antes de a varredura marcar `EXPIRED`.
- **Miniatura**: `/thumbnail` em `COMPLETED`. Antes disso, a prévia gerada no navegador para vídeos
  enviados nesta aba, e um ícone para os demais.

## 8. Envio

O gerenciador de envios vive fora da árvore de telas, para sobreviver à troca de rota e à tela de login.

1. **Validar** cada arquivo: não vazio, até 2 GiB, tipo `video/*`. Quando o navegador não informa o
   tipo (comum em `.mkv`), ele é deduzido da extensão. Recusados aparecem numa lista, com o motivo.
2. **Criar** todos com `POST /api/videos`, com o FPS e o formato escolhidos. Eles entram na lista na hora.
3. **Transmitir** dois vídeos por vez, com três partes simultâneas cada. O limite vem das seis conexões
   por host do HTTP/1.1. O `PUT` usa `XMLHttpRequest`, porque o `fetch` não informa o progresso do envio.
4. **Confirmar** com `POST /api/videos/:id/complete` e os `ETag`. A rota é idempotente, então repetir é seguro.

| Falha | Comportamento |
|---|---|
| Parte falha (rede ou 5xx) | Três novas tentativas com espera crescente; depois, "Falha no envio" |
| URL vencida (403), ou a menos de 1 min de vencer antes de um `PUT` | Pede URLs novas só para as partes que faltam (§4.3) |
| Navegador sem rede | Pausa sem gastar tentativas; retoma com as partes já enviadas preservadas |
| `complete` ou renovação com 409 `UPLOAD_EXPIRED` | "Falha no envio", sem "Tentar de novo": é preciso mandar o arquivo outra vez |
| `complete` com 422 `SIZE_MISMATCH` | O vídeo aparece como `FAILED` |
| 401 | Espera o login (§6) |

- **Cancelar** aborta os `PUT` e chama `DELETE /api/videos/:id`.
- Fechar ou recarregar a página com envio em andamento mostra o aviso do navegador.

## 9. Tempo real

- Uma conexão `EventSource` em `/api/videos/events` enquanto há sessão.
- `ready`: recarrega as consultas de vídeo, porque o que mudou antes dele não chega pelo SSE.
- `status`: atualiza o vídeo no cache e recarrega a lista, no máximo uma vez por segundo. Com filtro
  ativo, o vídeo que deixou de combinar some.
- `progress`: só move a barra, sem consulta. É ignorado se o vídeo não está em `PROCESSING`.
- O `EventSource` reconecta sozinho quando a rede cai, mas **desiste de vez quando a resposta não é
  200** (401, 502 num deploy). Nesse caso o front consulta `/api/me`: com 401, a sessão acabou; senão,
  abre outra conexão com espera de 1 s a 30 s.
- Sem conexão, uma faixa avisa e as barras ficam em cinza. O status continua certo ao voltar, pelo `ready`.

## 10. Visual

- Tokens de cor no [Anexo A](#anexo-a-tokens). Títulos em Sora, texto em Inter.
- O tema segue o sistema até a pessoa escolher outro, e a escolha fica no `localStorage`. Ele é aplicado
  antes da primeira pintura, para não piscar.
- O corte diagonal da miniatura avança com o progresso.
- A arte é a oficial do Pokémon Scyther, versionada no repositório, com crédito aos detentores no
  README. O repositório é público, e um pedido de remoção é um risco aceito pela equipe.
- Acessibilidade: tudo operável por teclado, foco visível, diálogos com `<dialog>`, mudanças de status
  anunciadas por `role="status"`, e `prefers-reduced-motion` respeitado.

## 11. Testes

- **Unitários e de tela** com `bun test`, Testing Library e happy-dom, com a API simulada na borda HTTP.
  Cobertura mínima de 80%.
- O gerenciador de envios recebe transporte e relógio de fora, para testar expiração, queda de rede e
  troca de sessão sem esperar.
- **E2E** com Playwright contra o compose completo, rodado localmente, em dois cenários: cadastrar,
  enviar, concluir e baixar; e enviar um arquivo inválido e ver a falha. Fora do CI, que não tem a stack.

## 12. Riscos aceitos

- **HTTP na AWS**: o endereço é o do NLB, sem TLS. Senha e cookie trafegam sem criptografia
  ([modelo de ameaças](../../security/threat-model.md)).
- **Sessão de 1 h sem renovação**: quem deixa o painel aberto entra de novo a cada hora.
- **O SSE não cai quando o token vence**: a API só valida na abertura. O fim da sessão aparece na
  próxima chamada.

## Anexo A: tokens

| Token | Claro | Escuro |
|---|---|---|
| `bg` | `#F4F8F1` | `#0D1510` |
| `surface` | `#FFFFFF` | `#141F18` |
| `raised` | `#FFFFFF` | `#365042` |
| `soft` | `#EBF2E6` | `#1F2E24` |
| `text` | `#14231A` | `#E8F1E6` |
| `muted` | `#526458` | `#9FB3A3` |
| `line` | `#D8E3D3` | `#2A3B2F` |
| `field-line` | `#7F9384` | `#5F7766` |
| `accent` | `#2F7D46` | `#86D38A` |
| `accent-hover` | `#266A3A` | `#A0DFA2` |
| `on-accent` | `#FFFFFF` | `#0D1510` |
| `vivid` | `#7CC576` | `#86D38A` |
| `blade` | `#E9E4C4` | `#D9D3AA` |
| `band` | `#12331F` | `#12291A` |
| `band-2` | `#2F7D46` | `#235C35` |
| `reg-a` | `#E9E4C4` | `#16261B` |
| `reg-b` | `#D3E7C8` | `#235C35` |
| `reg-cut` | `#2F7D46` | `#D9D3AA` |
| `danger` / `danger-soft` | `#A8323A` / `#F8E7E6` | `#F28B8F` / `#3A1D20` |
| `warn` / `warn-soft` | `#6F510A` / `#F6EDCB` | `#E5C566` / `#332B12` |
| `ok` / `ok-soft` | `#24653A` / `#E0F1DC` | `#9ADD9D` / `#1D3422` |

Quadros no MagicPath (id para o MCP): painel `488813155930222592`, estados `488815714245939200`,
entrar `488813158119641088`, criar conta `488815131418038272`.
