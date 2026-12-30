# Metodologia portátil — como trabalhar mock-first em qualquer repo

> **Para quem é este documento:** uma sessão de IA (Claude Code, Codex, Cursor,
> Gemini CLI, o que for) chegando **num repositório que nunca viu**, num projeto
> diferente, que precisa trabalhar do mesmo jeito que funcionou no
> `monorepo_sample`.
>
> **O que este documento NÃO é:** um resumo do que aquele repo tem. Ele é o
> **método**, destilado e genérico, com os pontos de adaptação marcados.
>
> **Convenções de leitura:**
> - `⟦PREENCHER: x⟧` — você (IA) resolve isso lendo o repo destino, e **reescreve
>   o marcador com o valor real** antes de começar a codar.
> - **BLOQUEIA** — não avance sem isso resolvido.
> - Origem: destilado de um projeto real de ~40h / 228 commits / 6 dias.

---

## 0. Onde este documento precisa morar

Um `.md` solto não é lido por ninguém. Portabilidade exige aterrissar no arquivo
que a ferramenta **auto-carrega no início da sessão**:

| Ferramenta | Arquivo |
|---|---|
| Claude Code | `CLAUDE.md` (raiz, e um por app em monorepo) |
| Codex / agentes genéricos | `AGENTS.md` |
| Gemini CLI | `GEMINI.md` |
| Cursor | `.cursorrules` |

**Primeira ação ao adotar este método num repo novo:** copiar o conteúdo
relevante para esses arquivos, versionado. Se o repo já tem regras próprias,
**não sobrescreva** — anexe uma seção e reconcilie divergências com o humano.

Um `AGENTS.md` de 3 linhas apontando pro `CLAUDE.md` já resolve duplicação:

```markdown
# AGENTS.md
Este repositório usa `CLAUDE.md` como documento único de processo.
Leia `CLAUDE.md` antes de qualquer alteração. Estado atual: `HANDOFF.md`.
```

---

## 1. A regra central

> **1. Front primeiro.** Construir a tela/feature contra o **mock** até funcionar
> ponta-a-ponta no modo de dev mockado. Então **PARAR e deixar o humano testar no
> browser e aprovar** — antes de qualquer trabalho de backend.
>
> **2. Backend depois, in-memory primeiro.** Implementar o repositório
> **in-memory** primeiro, deixar o use-case **verde no teste unitário** contra
> ele, **só então** escrever o repositório real (ORM/DB) + factory + rota + e2e.
> Trocar mock → API real por **último** e revalidar a mesma tela.

**Por quê:** cada camada fica provável em isolamento; o humano aprova a UX antes
de gastar backend; os diffs ficam revisáveis por camada; o mock vira
especificação executável do contrato.

**Como aplicar, literal:**

- Nunca comece o ORM antes do in-memory + spec do use-case verdes.
- Nunca comece o backend antes do smoke do front mockado ser **aprovado pelo
  humano**.

---

## 2. Pré-condições — **BLOQUEIA**

O método assume trilhos. Antes de prometer qualquer coisa, audite o repo destino:

| Trilho | O que é | Se não existir |
|---|---|---|
| **Camada de mock interceptável** | intercepta HTTP na fronteira do cliente (MSW, `nock`, `responses`, WireMock, cassetes VCR) | **Fase 0 obrigatória**: construir. Sem isso o método não roda. |
| **Modo dev apontando pro mock** | script isolado que sobe a UI contra o mock, em porta própria | criar o script + flag de env |
| **Contrato compartilhado** | schemas de request/response versionados num lugar só (Zod, Pydantic, protobuf, JSON Schema, OpenAPI) | criar; senão mock e backend divergem em silêncio |
| **Repository pattern com interface** | use-case depende de interface, não de ORM | sem isso "in-memory primeiro" não existe — refatore ou aceite que a fase 2 do backend some |
| **Suíte de teste em 2 níveis** | unit (rápido, sem DB) + e2e/integração (com DB) | mínimo: um nível rápido |
| **Seed / fixture de permissão e navegação** | se o app tem RBAC ou menu dinâmico | senão a tela nasce invisível em produção |

`⟦PREENCHER: qual trilho falta e o plano de fase 0⟧`

**Critério de aborto:** se a stack não admite interceptação de mock de forma
viável (ex.: renderização 100% server-side sem camada de fetch isolável), **diga
isso ao humano** e proponha o método alternativo, não force.

---

## 3. Gates — descubra, não copie

Comandos literais não transferem. O que transfere é a **forma**:

```
auto-fix de lint  →  formatador  →  build/typecheck  →  testes
```

**Antes de escrever a primeira linha de código**, derive do `package.json` /
`Makefile` / `pyproject.toml` / `justfile` do destino e preencha:

| Alvo | Gate resolvido |
|---|---|
| ⟦PREENCHER: app/pacote⟧ | `⟦PREENCHER: comandos, em ordem⟧` |
| ⟦PREENCHER: app/pacote⟧ | `⟦PREENCHER⟧` |

**Regras não negociáveis do gate:**

- **Sempre auto-fix + formatador antes**, nunca só o lint-check. Motivo: lint em
  modo report *falha* em coisas que o modo fix resolve sozinho (ordenação de
  import, por exemplo) — e pular o formatador faz o autosave do editor reformatar
  o arquivo depois, jogando ruído de estilo num diff futuro que não tem nada a
  ver.
- **Gate vermelho = não commita.** Nunca `--no-verify`. Nunca "corrijo depois".
- Rode o gate do **app que você tocou**, não do repo inteiro, se forem
  independentes.

---

## 4. Invariantes de fronteira — onde mock-first silenciosamente quebra

Esta é a parte que a ordem "front → back" não protege sozinha:

1. **O mock espelha o backend verbatim.** Mensagens de erro, casing de enums,
   shape do envelope, códigos de status. Divergiu, a troca mock→real explode e
   você descobre no fim.
2. **O contrato compartilhado carrega a forma do fio.** Escolha uma convenção
   (`snake_case` ou `camelCase`) e ela é lei no contrato.
3. **Refinamento só-de-UI fica local.** Confirmar-senha, lowercase de username,
   mensagem localizada — derive do schema compartilhado
   (`pick`/`omit`/`extend`/`partial`), não empurre pro contrato.
4. **Não force igualdade onde os lados legitimamente diferem.** Coerção de query
   string, refinamento de range, transform de registro — ficam locais.
5. **Regra dirigida por env é factory**, injetada por lado — nunca lida no
   import. Senão um lado carrega o env do outro.
6. **Ordem de adoção quando o contrato muda:** backend → frontend → mock, com
   **gate verde a cada passo**.

`⟦PREENCHER: convenção do fio adotada neste repo⟧`

---

## 5. Fases — o esqueleto

Adapte os nomes de arquivo; **a ordem é o que importa.**

### Parte 1 — Frontend, contra mock (branch própria)

| Fase | O quê | Gate |
|---|---|---|
| 1 | **Contrato** — schemas de request/response no pacote compartilhado | typecheck do contrato |
| 2 | **Cliente de API** + **mock** espelhando o backend verbatim | gate do front |
| 3 | **i18n** — namespace novo, se o app for localizado | gate do front |
| 4 | **Menu + permissão** — seed do mock, registro de navegação, labels | gate do front |
| 5 | **Página + lógica + diálogo** — CRUD completo, rota guardada | gate do front |
| 6 | **Testes** — componente (cold-load) + e2e | suíte verde |
| 7 | **Smoke no browser** — modo dev mockado | **olho humano** |

→ **PARADA DURA.** O humano abre, testa, aprova. Só então o merge do front.

> **A fase 4 é a mais esquecida.** Tela pronta, testada, e invisível no app
> porque ninguém registrou no menu / não deu permissão ao perfil. Se o app tem
> navegação dinâmica ou RBAC, essa fase não é opcional.

### Parte 2 — Backend, fecha o contrato (branch própria)

| Fase | O quê | Gate |
|---|---|---|
| 0 | Infra de pé (DB via container, healthy) | — |
| 1 | **Schema + migração** | compila |
| 2 | **Repositório** — interface → **in-memory** → real | compila |
| 3 | **Use-case + factory + teste unitário** contra o in-memory | **unit verde** |
| 4 | **Controllers + rotas + registro** | compila |
| 5 | **E2E das rotas** | e2e verde |
| 6 | **Seed** — módulo/tela/permissões, pra um deploy real mostrar a feature | — |
| 7 | **Trocar o mock pela API real e revalidar a mesma tela** | **olho humano** |

→ Docs + entrega.

**Tamanho de fase:** uma fase = **um passo coerente = um commit**. Calibração
observada: 15–40 min por fase. Fase que passou de ~1h provavelmente devia ter
sido duas.

---

## 6. Disciplina de branch, commit, merge, push

1. **Branch local a partir da principal.** Nunca commite **código** direto na
   principal.
   - *Exceção*: mudança **só-de-docs** pode ir direto, como commit `docs:`
     próprio.
2. **Commit por fase**, logo depois do gate passar. Conventional Commits. Stage
   estreito. Nunca deixe fase pronta sem commit; nunca misture trabalho não
   relacionado no mesmo commit.
3. **Merge** só depois da aprovação do humano nas fases que ele precisa ver.
4. **Só o humano dá push.** Nunca rode `git push`. Apague a branch local depois
   que ele confirmar o push.

**Trailer de commit — inclua o modelo:**

```
Co-Authored-By: ⟦PREENCHER: Nome e versão do modelo⟧ <noreply@anthropic.com>
```

> Isso importa. Num projeto real, o trailer foi padronizado como
> `Co-Authored-By: Claude` genérico e **212 de 228 commits perderam a
> identidade do modelo para sempre** — o histórico não consegue mais responder
> "com o que isso foi construído". Custa zero e é irrecuperável depois.

---

## 7. Protocolo com o humano

### Autonomia

Toque as fases **sozinho**, commitando entre elas. **Não pergunte a cada fase.**
Pare **só** nestes casos:

1. **Julgamento visual** — algo que precisa dos olhos do humano no browser.
2. **Push** — sempre dele, sem exceção.
3. **Decisão real** que você não consegue resolver com o repo e o pedido.
4. **Ação destrutiva** (apagar/mover/sobrescrever) — **liste o que será
   removido** e confirme antes.

Em corridas multi-fase repetitivas, sem nada essencial pra decidir, você também
pode **mergear a fase sozinho** (`merge --no-ff`, apagar branch). Push continua
sendo dele.

### Entrega ao humano — template obrigatório

No fim de cada bloco que precisa de olho humano, entregue um roteiro literal:

```markdown
## Para testar

1. Suba: ⟦PREENCHER: comando⟧ → abre em ⟦PREENCHER: URL⟧
2. Entre como: ⟦PREENCHER: usuário / senha do seed⟧
3. Vá em: ⟦caminho de cliques exato⟧
4. Observe: ⟦o que deve acontecer⟧
5. Seria bug se: ⟦o que indicaria problema⟧

Também teste com ⟦outro papel/perfil⟧ para confirmar que ⟦o gating⟧ funciona.
```

**Documente quais usuários/papéis o seed cria** — sem isso o humano não consegue
testar gating de permissão.

**Se ele reprovar:** volte para a fase correspondente. Não emende por cima da
tela aprovada pela metade.

### Estilo

`⟦PREENCHER: idioma da conversa⟧` na conversa. Uma pergunta por vez, sem caixa de
múltipla escolha. Texto de UI no código em `⟦PREENCHER: idioma⟧`.

---

## 8. Honestidade e verificação

- **Evidência antes de afirmação.** Não diga "está verde" sem ter rodado. Cole a
  saída real.
- Teste vermelho **se reporta vermelho**, com a saída. Passo pulado **se declara
  pulado**.
- Terminou e verificou? Afirme direto, sem hedging.
- **Não alargue o escopo.** O pedido é o entregável. Achou problema adjacente
  real: diga em uma frase, registre no backlog, continue o que foi pedido.
- Parte do escopo bloqueada: **entregue todo o resto completo** e diga
  explicitamente o que ficou de fora e por quê.

---

## 9. Estado entre sessões (o que faz outra IA continuar)

Um arquivo único `HANDOFF.md` na raiz, **reescrito** (não acumulado) ao fim de
cada bloco, apontado pelo `AGENTS.md`/`CLAUDE.md`.

```markdown
# HANDOFF

**Atualizado:** ⟦data⟧ · **Modelo:** ⟦modelo⟧

## Estado
⟦Uma frase: onde o projeto está.⟧

## Concluído no último bloco
- ⟦item⟧ — commit `⟦hash⟧`

## Branch viva
`⟦nome⟧` — ⟦o que tem nela⟧ · ⟦mergeada? pendente de push?⟧

## Próximo passo
⟦A fase exata a retomar, com o arquivo/comando de entrada.⟧

## Pendências e backlog
- ⟦item⟧

## Prompt de retomada (copiar e colar)
> ⟦texto pronto que reabre o trabalho numa sessão nova⟧
```

**Pendente de push é a informação mais importante do arquivo** — é a única coisa
que a IA nova não consegue deduzir do repo.

---

## 10. Pegadinhas — o que efetivamente mordeu

Estas não se deduzem do código. Existem só porque foram escritas.

| Sintoma | Causa | Fix |
|---|---|---|
| Tela pronta, testada, **invisível no app** | fase de menu + permissão pulada | seed do módulo/tela/permissão + registro de nav |
| Teste de componente passa isolado, quebra na suíte | estado vazado entre testes | **cold-load**: importar o módulo dentro do teste, resetar store/cache |
| Diff futuro cheio de mudança de estilo alheia | pulou o formatador; autosave do editor reformatou depois | rodar formatador antes de **todo** commit |
| Boot de auth executa duas vezes, sessão se perde | StrictMode/double-invoke em dev | **single-flight**: uma promise compartilhada para o refresh |
| Diff de backend com milhares de linhas irrelevantes | cliente de ORM gerado versionado | conferir se deve ser versionado; se sim, avisar que o volume não é código escrito |
| App sobe com tela preta depois de clonar | arquivo de env local **gitignored** não foi copiado | documentar o `.env.example` **e** os arquivos locais que precisam ser criados à mão |
| Mock e backend divergem, descoberto só na troca | mensagem/casing de erro não espelhados | invariante §4.1 desde o primeiro dia |

`⟦PREENCHER: adicione aqui as pegadinhas deste repo assim que morderem⟧`

---

## 11. Segredos e env

- Arquivo de env real **gitignored**; só o `.env.example` é versionado.
- Nunca commite segredo. Se achar um commitado, **pare e avise o humano** — não
  "conserte" sozinho reescrevendo histórico.
- Documente as variáveis que o **modo mock** exige (costumam ser diferentes das
  do modo real).

---

## 12. Exemplo trabalhado — construa um, no stack do destino

O que mais acelera uma IA nova não é a doutrina: é **um exemplo completo, real e
verificado**, no stack daquele repo.

**Método para produzir esse exemplo** (não copie um exemplo de outro repo):

1. **Construa a feature de verdade**, seguindo as fases acima, do começo ao fim.
2. **Escreva o guia a partir do que funcionou** — comandos copiáveis, arquivos
   completos, não trechos.
3. **Re-execute o guia literalmente** — idealmente com um agente de contexto
   zero, que só pode fazer o que está escrito. Todo lugar onde ele travar é um
   buraco no guia.
4. **Corrija o guia. Reverta a feature** (ou mantenha, se for útil).
5. Registre a **branch de baseline** para reproduzir do zero.

Escolha uma feature **entediante e completa** (um CRUD com permissão) em vez de
uma interessante e parcial. O valor está na cobertura da trilha, não na
complexidade.

---

## 13. Checklist de adoção neste repo

Antes de codar qualquer coisa:

- [ ] Li as regras que **já existem** no repo (`CLAUDE.md`/`AGENTS.md`/`README`
      de contribuição) e reconciliei com este documento
- [ ] Auditei os trilhos da §2 e listei o que falta
- [ ] Resolvi a tabela de gates da §3 com comandos reais
- [ ] Confirmei a convenção do fio (§4)
- [ ] Confirmei o idioma de conversa e o de UI (§7)
- [ ] Confirmei o nome da branch principal e a política de push
- [ ] Criei/atualizei o `HANDOFF.md` (§9)
- [ ] Confirmei com o humano o **nível de autonomia** (§7)

---

---

# Apêndice — Modelos usados no projeto de origem

Levantamento de **quais modelos construíram o `monorepo_sample`** — e por que a
resposta é só parcial.

## Evidência direta: trailers de commit

**16 commits** carregam modelo explícito:

```
Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>
```

Cobrem `d753e9e` (22/06 11:55) → `a7c5d7f` (22/06 15:43): baselines de api+web,
workspace pnpm, pacote de contratos, docs raiz.

**Os outros 212 commits** carregam só `Co-Authored-By: Claude` — genérico, sem
modelo.

**A causa é rastreável.** O commit `7931b47` — *"docs: add root CLAUDE.md and
AGENTS.md"*, em **22/06 15:45**, dois minutos depois do último trailer com
modelo — é exatamente onde o `CLAUDE.md` prescreveu o trailer genérico. A regra
escrita apagou a identidade do modelo do histórico dali em diante.

## Evidência indireta: `~/.claude/stats-cache.json`

`dailyModelTokens` — **global da máquina**, não por projeto, e trunca em 23/06
(`lastComputedDate`):

| Dia | Tokens por modelo |
|---|---|
| 15/06 | opus-4-8 462k · sonnet-4-6 96k |
| 16–21/06 | **opus-4-8** exclusivo (1,0M–3,5M/dia) + haiku-4-5 residual |
| **22/06** | **opus-4-8 3,40M** · haiku-4-5 26k |
| **23/06** | **opus-4-8 2,46M** · haiku-4-5 25,6k |

O haiku-4-5 é ~1% do volume — consistente com tarefas auxiliares do harness
(título de conversa etc.), não com escrita de código. **24 a 28/06 não estão no
cache.**

## Evidência perdida: transcripts

Em `~/.claude/projects/<projeto>/` sobrou **só o JSONL da sessão atual**. Os de
junho foram purgados. `file-history/` não tem nada da semana 22–28/06.
`history.jsonl` não grava modelo. `telemetry/` só tem eventos recentes.

## Veredito

| Período | Modelo | Confiança |
|---|---|---|
| 22/06 11:55–15:43 | **Claude Opus 4.8 (1M context)** | **Certeza** — assinado no commit |
| 22–23/06 restante | **Opus 4.8** | **Alta** — nenhum outro modelo grande nos dias |
| 24–28/06 | provavelmente **Opus 4.8** | **Inferência** — 15/06→23/06 contínuo, sem sinal de troca; **sem evidência** |

O projeto quase certamente foi construído inteiro em **Claude Opus 4.8 com
janela de 1M de contexto**, mas só as primeiras ~4h têm prova documental.

## A lição, que já está na §6

Mantenha o modelo no trailer de commit. É a única forma de o histórico responder
essa pergunta depois — e não dá pra recuperar retroativamente.
