# Tempo de desenvolvimento — monorepo_sample

> Levantamento a partir do histórico de git (228 commits) + memória do projeto.
> Gerado em 2026-08-17.
>
> **Método:** tempo "ativo" = soma das sessões de commit, onde um intervalo maior
> que 45 min entre commits consecutivos conta como pausa. Cada sessão recebe
> +15 min de margem (trabalho antes do primeiro commit da sessão). É uma
> aproximação **por baixo**: pensar, ler e testar no browser sem commitar não
> aparece. Blocos de <2 commits ficam com o piso de 15 min.

---

## 1. Total do repositório

- **Calendário:** 22/06/2026 11:55 → 28/06/2026 14:45 = **6 dias e ~3h**
- **Tempo ativo:** **~40h** (1 dia 15h51) em **228 commits** / **29 sessões**
- **Modelo:** Claude Opus 4.8 (1M context) — ver §8

### Por dia

| Dia | Ativo | O que rolou |
|---|---|---|
| 22/06 | ~3h45 | baseline api+web, pnpm workspace, `@root/contracts`, docs raiz, CI, início do Controle de Acesso |
| 23/06 | ~5h40 | Controle de Acesso core (front+back), is_active, landing screen, docs RBAC, `is_system` |
| 24/06 | ~10h40 | gym soft-delete, breadcrumb/PageHeader, filtro de grants, invariante 1-default, autofocus, passada responsiva |
| 25/06 | ~5h40 | redesign RBAC (catálogo de permissões), fine-grained (free-key actions), enforcement por rota + bateria de segurança |
| 26/06 | ~7h10 | auditoria PM dos `.tsx`, fix auth boot/StrictMode, i18n frontend (P1–P7), i18n de erros do backend |
| 27/06 | ~5h15 | how-to guide (pt-BR + EN), feature Notices (front + back) como exemplo validado |
| 28/06 | ~25min | ajustes de doutrina nos docs |

---

## 2. Cronologia completa — todos os blocos, em sequência

23 blocos de trabalho, na ordem em que aconteceram. Soma: **39,6h** (o resto
até ~40h são commits soltos fora de bloco).

| # | Bloco | Janela | Commits | Ativo |
|---|---|---|---|---|
| 1 | **Baseline + monorepo pnpm** | 22/06 11:55→13:00 | 8 | **1h20** |
| 2 | **`@root/contracts`** | 22/06 14:21→15:34 | 7 | **0h49** |
| 3 | **Docs raiz** (README/PROJECT/CLAUDE/AGENTS) | 22/06 15:43→15:50 | 3 | **0h22** |
| 4 | **CI do monorepo** | 22/06 15:59→16:13 | 4 | **0h29** |
| 5 | **Housekeeping + HANDOFF** | 22/06 16:26→16:45 | 4 | **0h34** |
| 6 | **Controle de Acesso — core** | 22/06 19:54→23/06 18:03 | 16 | **4h39** |
| 7 | **Padroniza scripts e2e** | 23/06 23:08→23:46 | 4 | **0h53** |
| 8 | **`is_system` — proteção de sistema** | 23/06 23:54→24/06 01:23 | 11 | **1h44** |
| 9 | **Confirm-on-deactivate** | 24/06 01:33→09:31 | 4 | **0h34** |
| 10 | **Gym soft-delete + browse + pager** | 24/06 09:52→11:41 | 12 | **2h04** |
| 11 | **Breadcrumb + PageHeader** | 24/06 11:51→12:56 | 9 | **1h20** |
| 12 | **Filtro de módulo nos grants + MultiSelect** | 24/06 13:09→14:03 | 8 | **1h09** |
| 13 | **Form autofocus** | 24/06 15:14→15:22 | 5 | **0h23** |
| 14 | **Invariante single-default-profile** | 24/06 15:49→16:44 | 8 | **1h10** |
| 15 | **Passada responsiva** | 24/06 18:17→25/06 08:47 | 21 | **4h24** |
| 16 | **RBAC redesign** (catálogo de permissões) | 25/06 10:36→17:42 | 12 | **2h20** |
| 17 | **RBAC fine-grained + enforcement** | 25/06 18:31→23:03 | 15 | **2h00** |
| 18 | **Auditoria PM dos `.tsx`** | 25/06 23:37→26/06 14:57 | 10 | **1h56** |
| 19 | **Fix auth boot × StrictMode** | 26/06 14:57→15:27 | 4 | **0h45** |
| 20 | **i18n frontend (P1–P7)** | 26/06 16:57→20:49 | 22 | **3h08** |
| 21 | **i18n de erros do backend** | 26/06 21:26→23:08 | 12 | **1h57** |
| 22 | **How-to guide + feature Notices** | 27/06 01:41→16:49 | 27 | **5h14** |
| 23 | **Doutrina de docs** | 28/06 14:36→14:45 | 2 | **0h24** |

### Os 5 maiores

1. **How-to + Notices** — 5h14 (13%)
2. **Controle de Acesso core** — 4h39 (12%)
3. **Passada responsiva** — 4h24 (11%)
4. **i18n frontend** — 3h08 (8%)
5. **RBAC redesign** — 2h20 (6%)

### Por natureza do trabalho

| Natureza | Ativo | % |
|---|---|---|
| **Controle de Acesso** (blocos 6, 8, 9, 12, 14, 16, 17) | ~13h20 | **34%** |
| **Transversal de UX/plataforma** (11, 13, 15, 18, 19) | ~8h48 | 22% |
| **i18n** (20, 21) | ~5h05 | 13% |
| **Documentação/tutorial** (22) | ~5h14 | 13% |
| **Infra do monorepo** (1–5, 7, 23) | ~4h51 | 12% |
| **Feature de domínio** (10 — Gyms) | ~2h04 | 5% |

Leitura: **um terço** do projeto foi Controle de Acesso; **infra pura foi só 12%**.

---

## 3. Por tela — Módulos, Telas, Perfis, Usuários

> **A parte principal.** Ressalva: o git **não separa** as telas. As 4 foram
> entregues em **commit único de cada lado**. Os números por tela abaixo são
> **rateio por LOC escrito à mão**, não medição.

Commits de origem:

| Lado | Commit | Janela | Total |
|---|---|---|---|
| Frontend | `a404136` `feat(web): access-control admin screens (modules, screens, profiles, users)` | 21:08 → 22:32 (22/06) | **84 min pras 4** |
| Backend | `5349f6f` `feat(api): access-control backend (RBAC models, requireScreen, CRUD, seed)` | 13:24 → 13:57 (23/06) | **33 min pras 4** |

### Rateio estimado

| Tela | Frontend (de 84 min) | Backend (de 33 min) |
|---|---|---|
| **Perfis** (+ `profile-detail`, editor de grants) | ~36 min | ~11 min |
| **Telas** (screens) | ~23 min | ~8 min |
| **Módulos** | ~18 min | ~6 min |
| **Usuários** (card de perfis no `user-edit`) | ~8 min | ~5 min |

LOC hand-written que embasaram o rateio (frontend, `a404136`):

- profiles: 626 (`profile-detail.tsx` 163 + `use-profile-detail-pm.ts` 148 + `profile-dialog.tsx` 146 + `profiles.tsx` 130 + `use-profiles-pm.ts` 39)
- screens: 398 (`screen-dialog.tsx` 213 + `screens.tsx` 122 + `use-screens-pm.ts` 63)
- modules: 314 (`module-dialog.tsx` 157 + `modules.tsx` 118 + `use-modules-pm.ts` 39)
- users: 138 (`use-user-profiles-pm.ts` 66 + `user-profiles-card.tsx` 61 + `user-edit.tsx` 11)

### Por que a distribuição é essa

- **Perfis domina** — única com tela de detalhe (`profile-detail` + PM = 311 linhas) mais o editor de grants (TransferTable).
- **Usuários é a mais barata** — reaproveitou a tela de edição de usuário que já existia; só ganhou o card de perfis.

### Infra compartilhada (~90 min, não rateada nas telas)

Construída antes das telas, consumida pelas 4:

| Commit | Janela | O quê |
|---|---|---|
| `f7742dc` | 20:03 → 20:14 | MSW mocks + store semeado para RBAC |
| `093c2b1` | 20:14 → 20:30 | permission context, `can()`, nav data-driven, route guards |
| `a02dd31` | 20:30 → 20:44 | fix de tokens do demo-user |
| `9c8b2c4` | 20:44 → 21:08 | `TransferTable` reusável (multi-select + drag-and-drop) |
| (em `a404136`) | — | `confirm-dialog`, clients de API, rotas |

---

## 4. O módulo Controle de Acesso inteiro

Não foi uma fatia contínua — veio em **4 blocos**, ao longo de 4 dias:

| Bloco | Janela | Ativo | O quê |
|---|---|---|---|
| **Core** | 22/06 19:54 → 23/06 18:03 | **4h39** | contracts, MSW, `can()`, guards, 4 telas, backend RBAC, seed, `is_active`, landing screen, catálogo de menu via `/me/permissions`, docs |
| **Follow-ups G0–G6** | 23/06 23:08 → 24/06 16:44 | **4h40** | `is_system` + 409 guards, confirm-on-deactivate, filtro de módulo nos grants + MultiSelect, invariante 1-default |
| **Redesign RBAC** | 25/06 10:36 → 17:42 | **2h20** | catálogo de permissões, kill switch, badges de grant, guards de delete/deactivate |
| **Fine-grained** | 25/06 18:31 → 23:03 | **2h00** | `action` como free key, `actions[]`, colapso do módulo Gym, enforcement em toda rota, bateria de segurança e2e |

### **Total: ~13h20** — de ~40h → **~34% do projeto**

**Fora disso**, as telas de AC ainda foram tocadas pelas passadas transversais:
responsivo (bloco 15, ~4h24), auditoria PM (bloco 18, ~1h56), i18n (blocos 20–21,
~5h05) — não contabilizadas acima porque cobriram o app inteiro.

### A observação que mais importa

A **primeira versão** das 4 telas custou **~2h** (84 min front + 33 min back).
O módulo inteiro custou **13h20**. Ou seja: **~85% do custo foi refinamento**,
não construção — `is_system`, invariantes, redesign do modelo de permissões duas
vezes, enforcement server-side, guards de deleção.

Traduzindo: **a primeira versão de um CRUD com permissão é barata; acertar o
modelo de autorização é que é caro.**

---

## 5. i18n — o custo de localizar depois

Bloco 20 (frontend) executado em **7 fases**, cada uma com commit + merge próprios:

| Fase | O quê | Ativo |
|---|---|---|
| P1 | infra i18n + seletor de idioma (en-US/pt-BR) | 41 min |
| P2 | datas locale-aware via date-fns | 15 min |
| P3 | superfície de auth | 15 min |
| P4 | superfície de account + `common:errors` | 15 min |
| P5 | check-ins + dashboard | 15 min |
| P6 | chrome (sidebar/breadcrumb/catálogo) + gyms + **admin (users, modules, profiles, screens)** | 65 min |
| P7 | hardening + docs + fix do auth-layout | 100 min |

Bloco 21 (backend, **1h57**): registry de códigos de erro no contrato → `AppError`
+ handler central na api → resolução no web + aposentadoria da
`VITE_PASSWORD_MESSAGE` → mocks espelhando os códigos.

**~5h05 no total** para localizar um app que já estava pronto. Se i18n estivesse
na fase 3 do how-to desde o primeiro dia, boa parte disso não existiria — foi
retrabalho puro em ~30 arquivos.

---

## 6. How-to + Notices — o exemplo validado

Bloco 22, o maior (**5h14**). Sequência real:

| Etapa | Janela | Ativo |
|---|---|---|
| How-to pt-BR redigido (front + back) | 27/06 01:41→01:43 | 17 min |
| Review pass 1 (comandos fenced, formato de path, pegadinhas) | 10:29 | 15 min |
| **Notices — FRONTEND** (contracts → api+mock → i18n → menu/permissão → página+PM+diálogo → testes) | 11:30→14:18 | **183 min** |
| Review pass do guia de front | 14:20 | 15 min |
| **Notices — BACKEND** (schema+migration → repos → use-case+unit → controllers/rotas → e2e → seed) | 14:38→15:51 | **88 min** |
| Review pass do guia de back + prettier | 15:51→16:11 | 35 min |
| Baseline `how-to-base` + tradução EN + HANDOFF | 16:28→16:49 | 36 min |

**Notices ponta a ponta: 271 min (~4h30)** — front 183, back 88. Ratio front:back
= **2,1:1**, coerente com o Controle de Acesso (84:33 = 2,5:1).

O guia foi escrito **a partir do que funcionou**, depois re-executado literalmente
para achar buracos. Custo do guia em si (redação + 3 passes de review + tradução):
**~1h43** — cerca de **38% do custo da feature** que ele documenta.

---

## 7. Leitura rápida

- Projeto inteiro: **~40h ativas** em **6 dias corridos**, 228 commits.
- Controle de Acesso completo: **~13h20** (~34%) — dos quais só **~2h** foi a
  primeira versão das 4 telas.
- Ratio **frontend : backend ≈ 2:1** de forma consistente, em dois módulos
  independentes (AC e Notices) — o mock-first coloca o custo na frente.
- **Refinamento > construção**: ~85% do custo do módulo principal veio depois da
  primeira versão funcionar.
- Retrabalho evitável identificado: **i18n (~5h)** e **passada responsiva (~4h24)**
  — ambos seriam mais baratos se fossem fase padrão desde o começo. Juntos, **~24%
  do projeto**.

---

## 8. Qual modelo construiu isso

### Evidência direta — trailers de commit

**16 commits** (22/06 11:55 → 15:43) carregam:

```
Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>
```

**Os outros 212** carregam só `Co-Authored-By: Claude`, genérico.

A causa é rastreável: o commit `7931b47` *"docs: add root CLAUDE.md and
AGENTS.md"* (22/06 **15:45**, dois minutos após o último trailer com modelo)
padronizou o trailer genérico. A regra escrita apagou a identidade do modelo do
histórico dali em diante.

### Evidência indireta — `~/.claude/stats-cache.json`

`dailyModelTokens`, global da máquina, truncado em 23/06:

| Dia | Tokens por modelo |
|---|---|
| 15/06 | opus-4-8 462k · sonnet-4-6 96k |
| 16–21/06 | **opus-4-8** exclusivo (1,0M–3,5M/dia) + haiku-4-5 residual |
| **22/06** | **opus-4-8 3,40M** · haiku-4-5 26k |
| **23/06** | **opus-4-8 2,46M** · haiku-4-5 25,6k |

haiku-4-5 é ~1% — tarefas auxiliares do harness, não escrita de código.

### Evidência perdida

Só sobrou o JSONL da sessão atual em `~/.claude/projects/<projeto>/`. Transcripts
de junho purgados. `file-history/` sem nada de 22–28/06. `history.jsonl` não grava
modelo.

### Veredito

| Período | Modelo | Confiança |
|---|---|---|
| 22/06 11:55–15:43 | **Claude Opus 4.8 (1M context)** | **Certeza** — assinado |
| 22–23/06 restante | **Opus 4.8** | **Alta** |
| 24–28/06 | provavelmente **Opus 4.8** | **Inferência**, sem evidência |

Quase certamente **Opus 4.8 com 1M de contexto** no projeto inteiro, mas só as
primeiras ~4h têm prova documental.

**Lição:** manter o modelo no trailer de commit. Custa zero, é a única forma de o
histórico responder isso depois, e não dá pra recuperar retroativamente.
