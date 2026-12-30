# scyther-web Implementation Plan

> **For agentic workers:** implemente fatia por fatia, test-first. Cada fatia é um branch e um PR
> para a `main` do repositório indicado. A A1 e a W0 também têm um PR no `scyther-chart`.

**Goal:** entregar as telas do Scyther integradas à API real, com os acréscimos de API que elas exigem.

**Spec:** [`2026-12-29-scyther-web-design.md`](../specs/2026-12-29-scyther-web-design.md)

**Issues:** #39 no `scyther-docs`, com uma sub-issue por fatia.

**Prazo:** entrega do hackathon em 2027-01-29. Alvo interno: front utilizável até 2027-01-03.

**Tech Stack:** Bun 1.5, React 19, Vite 8, TanStack Router e Query, Tailwind 4, `lucide-react`,
`openapi-typescript` + `openapi-fetch`, Testing Library + happy-dom, Playwright.

## Global Constraints

- Branches em inglês; commits e títulos de PR em inglês no Conventional Commits; corpo de PR em
  português. Nada direto na `main`.
- Evitar comentários no código.
- Textos da interface em pt-BR, rotas e código em inglês.
- As rotas existentes da `scyther-api` não mudam. O prefixo `/api` é do `scyther-web` (spec §4.1).
- Na API, seguir o padrão do §3 do design dela: classes, um controller por ação, schema por rota, fakes
  nos unitários.
- `bun lint`, `bun fmt --check`, `bun check` e `bun test` passando, com cobertura de 80% ou mais.
- O PR que muda o comportamento da API atualiza junto o design dela e o README do serviço.

## Ordem

| Fatia | Repositório | Depende de |
|---|---|---|
| A1: cookie e logout | `scyther-api`, `scyther-chart` | - |
| A2: renovar URLs das partes | `scyther-api` | A1 |
| A3: nome do arquivo no download | `scyther-api` | - |
| W0: fundação e proxy `/api` | `scyther-web`, `scyther-chart` | - |
| W1: conta e sessão | `scyther-web` | A1, W0 |
| W2: lista e detalhe | `scyther-web` | W1 |
| W3: envio | `scyther-web` | W2; A2 só para a renovação |
| W4: tempo real | `scyther-web` | W2 |
| W5: baixar, reprocessar, excluir | `scyther-web` | W2; A3 só para o nome |
| W6: sem conexão, acessibilidade, E2E | `scyther-web` | W3, W4, W5 |

A1, A3 e W0 começam em paralelo. W3, W4 e W5 também, depois da W2.

**Se o tempo apertar**, cortar nesta ordem: E2E, renovação de URLs (A2), estados refinados da W6.
A1 e W0 a W5 são o mínimo para gravar o vídeo.

## Review Focus

- Envio em andamento, sessão vence, **outra** pessoa entra → nenhum `complete` sai na sessão nova.
- `redirect=//site.com` no login → vai para `/`.
- Bearer inválido junto com cookie válido → 401.
- Upload que passa de 15 min → termina, sem repetir as partes já enviadas.
- `PENDING_UPLOAD` depois de recarregar a página → "Envio interrompido", nunca "Enviando".
- SSE com 502 durante um deploy → reconecta.
- `X-Forwarded-For` no nginx do front → o rate limit do login vê o IP do cliente, não o do ingress nem o do nginx.
- `/api/metrics` e `/api/ready` pelo front → 404.

---

### A1: Sessão em cookie e logout (#40)

- [ ] Cookie `scyther_session` no login, `POST /auth/logout`, guard com Bearer ou cookie, `COOKIE_SECURE`.
- [ ] Chart e compose: `COOKIE_SECURE`.
- [ ] Docs: design da API (§5, §6, §11, §15), README, diagrama 9 (Mermaid e PNG).
- [ ] PRs `feat(auth): keep the session in a cookie` e `feat(chart): configure the session cookie`.

### A2: Renovar as URLs das partes (#41)

- [ ] Caso de uso, controller, rota e schema de `POST /videos/:id/parts` (spec §4.3).
- [ ] Teste pela aplicação composta: a parte enviada com a URL renovada entra no `complete`.
- [ ] Docs: ADR 0003 (consequências), design da API (§6, §7), README.
- [ ] PR `feat(video): renew presigned part urls`.

### A3: Nome do arquivo no download (#42)

- [ ] `presignDownload` com `ResponseContentDisposition` para o zip (spec §4.4).
- [ ] Testes com acento, aspas e nome sem extensão.
- [ ] PR `feat(video): name the zip after the video`.

### W0: Fundação e proxy `/api` (#43)

- [ ] Tailwind 4 com os tokens do Anexo A, tema claro e escuro, fontes locais.
- [ ] Arte e logo baixados do MagicPath para `src/assets`, com crédito no README.
- [ ] Componentes de `ui/`: botão, campo, diálogo, selo, progresso, aviso.
- [ ] Router com as quatro rotas.
- [ ] Proxy `/api` no Vite e no nginx da imagem, como template com `API_URL` (spec §4.1).
- [ ] Chart: ingress só para o front, `API_URL`, `emptyDir` do `conf.d` e 2 réplicas; compose com `API_URL`;
      READMEs e o comando do k6 no roteiro do vídeo.
- [ ] Cliente da API, formato de erro e script `sync-api`.
- [ ] O PR do chart entra depois do PR do front: a imagem antiga não repassa `/api`.
- [ ] PRs `feat: add the app foundation` e `feat(chart): route all traffic through the web app`.

### W1: Conta e sessão (#44)

- [ ] Tipos regenerados com a A1 na `main`.
- [ ] Telas de entrar e criar conta, com os erros da spec §6.
- [ ] Guarda de rota, `redirect` interno, menu da conta, sair, sessão expirada.
- [ ] PR `feat: add sign in, sign up and session handling`.

### W2: Lista e detalhe (#45)

- [ ] Lista paginada, filtro, rótulos da spec §7, miniaturas de `COMPLETED`.
- [ ] Estados de carregando, vazio, erro e filtro sem resultado.
- [ ] `/videos/:id` com o detalhe aberto e o caso de não encontrado.
- [ ] PR `feat: list videos and show their details`.

### W3: Envio (#46)

- [ ] Gerenciador de envios (spec §8) com transporte e relógio injetados.
- [ ] Área de soltar, FPS, formato, recusados, prévia local.
- [ ] Integração com a sessão: esperar o login, descartar se entrar outra pessoa.
- [ ] Cancelar, tentar de novo, aviso ao fechar a página.
- [ ] Renovação de URLs, quando a A2 estiver na `main`.
- [ ] PR `feat: upload videos straight to s3`.

### W4: Tempo real (#47)

- [ ] Conexão SSE com reabertura (spec §9), cache e progresso.
- [ ] Barra de processamento e corte diagonal na miniatura.
- [ ] PR `feat: follow videos in real time`.

### W5: Baixar, reprocessar e excluir (#48)

- [ ] Download por link, reprocessar com FPS e formato, excluir com confirmação.
- [ ] Recusas da API (409, 410) recarregam o vídeo e explicam o motivo.
- [ ] PR `feat: download, reprocess and delete videos`.

### W6: Robustez e E2E (#49)

- [ ] Faixa de sem conexão, foco, leitor de tela, `prefers-reduced-motion`, telas estreitas.
- [ ] Playwright com os dois cenários e o comando documentado no README.
- [ ] Evidências na [matriz de rastreabilidade](../../traceability.md).
- [ ] PR `test: cover the main flow end to end`.
