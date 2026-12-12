# SimuWatch — Plano de Implementação

> **Para agentes executores:** SUB-SKILL OBRIGATÓRIA: use `subagent-driven-development` (recomendado) ou `executing-plans` para executar este plano tarefa a tarefa. Passos com checkbox (`- [ ]`) servem de rastreio. **Nesta fase o plano NÃO é executado** (somente documentação).

**Goal:** construir o SimuWatch — monitoramento sintético caixa‑preta de 2 apps canvas, com contrato JSON validado, Quality Gate por severidade, painel estático e CI/CD no GitHub Actions/Pages.

**Architecture:** monorepo npm workspaces. `packages/core` é domínio puro (contratos, schema, gate, allowlist). `packages/collector` interpreta cenários declarativos com Playwright e lê canvas + HUD em DOM. `packages/cli` orquestra coleta e publicação. `apps/*` são as duas cobaias e o painel estático.

**Tech Stack:** Node 22 LTS · TypeScript estrito · Vite · Canvas 2D API · Playwright · Vitest · Ajv · GitHub Actions · GitHub Pages.

**Spec:** [`spec.md`](./spec.md) · **Design:** [`design.md`](./design.md)

**Caminhos:** os caminhos de código são relativos à raiz do projeto (`ejr-pe-t16e1-fap26pi/`), **um nível acima de `sdd/`**.

## Global Constraints

- Node **22 LTS**; **npm workspaces**; TypeScript **strict**.
- Gate: `blockOnCritical = true` · `maxMajorFailures = 1` · `minApprovedRate = 0.95` · `minScenariosForRate = 20` · `maxConsecutiveInconclusive = 2`.
- Timeouts: cenário **60 s**; execução **10 min**.
- Cadência: cron `*/30 * * * *`.
- Retenção: screenshots **7 dias**; traces **30 dias**; JSON permanente; índice com **30 execuções**.
- Limiar visual `VIS-01`: **0,1%** de pixels diferentes.
- Exit codes: `0` aprovado/aviso · `1` reprovado · `2` inconclusivo.
- Allowlist: produção **somente HTTPS**; `http://localhost`/`127.0.0.1` só em `environment=local`.
- Base do Pages: `/projetoIntegrador-pe-16-fap/ejr-pe-t16e1-fap26pi/`.
- UI em pt‑BR; identificadores de código em inglês.
- **Proibido** `window.__test`/hooks; observação só por canvas + HUD em DOM.
- **Proibido** `sleep` fixo em testes/coleta; usar espera por condição.

## Review Focus

1. `RunReport` sem cenários aplicáveis → `approvedRate` **0**, nunca `NaN`; gate não divide por zero. (Task 3/4)
2. Histórico ausente/curto ou de outro alvo → consecutivas não quebram nem disparam errado. (Task 4)
3. Tentativas de burlar a allowlist: esquema maiúsculo, host com ponto final, `user:pass@host`, IP literal, porta não‑443 → rejeitar em produção. (Task 5)
4. IDs de cenário duplicados ou `steps` vazio → carregador rejeita; execução vira `inconclusivo`. (Task 6)
5. Falha ao gravar screenshot/trace → status nunca fica `passou`; motivo registrado. (Task 9)

---

### Task 1: Scaffold do monorepo

**Files:**
- Create: `package.json`, `tsconfig.base.json`, `vitest.config.ts`, `.gitignore`
- Create: `packages/core/package.json`, `packages/collector/package.json`, `packages/cli/package.json`
- Create: `apps/arena-robos/package.json`, `apps/labirinto/package.json`, `apps/dashboard/package.json`

**Interfaces:**
- Produces: workspaces `@simuwatch/core`, `@simuwatch/collector`, `@simuwatch/cli`; scripts `test`, `build`.

- [ ] **Step 1: Criar `package.json` raiz** com `"private": true`, `"workspaces": ["packages/*", "apps/*"]`, scripts `test` (`vitest run`) e `build` (`npm -ws run build`).
- [ ] **Step 2: Criar `tsconfig.base.json`** com `strict: true`, `target: ES2022`, `module: ESNext`, `moduleResolution: Bundler`, `types: ["node"]`.
- [ ] **Step 3: Criar `vitest.config.ts`** com `test.include: ["packages/**/*.test.ts"]`.
- [ ] **Step 4: Instalar** `typescript vitest ajv @types/node vite @playwright/test` na raiz; `npx tsc -v` deve imprimir `5.x`.
- [ ] **Step 5: Criar `.gitignore`** com `node_modules/`, `dist/`, `playwright-report/`.
- [ ] **Step 6: Verificar** `npm ls --depth=0` (sem erro) e **commit** `chore: scaffold monorepo`.

### Task 2: `core` — tipos + contratos JSON Schema + validadores

**Files:**
- Create: `packages/core/src/types.ts`
- Create: `packages/core/src/schema.ts`
- Create: `packages/core/src/index.ts`
- Test: `packages/core/test/schema.test.ts`

**Interfaces:**
- Produces: `RunReport`, `TargetReport`, `ScenarioResult`, `RunSummary`, `Policy`, `Verdict`, `ScenarioDefinition`, `Allowlist`, `Index` (spec §5); `validateRunReport`, `validatePolicy`, `validateScenario`, `validateAllowlist` → `{ ok: true; value } | { ok: false; errors: string[] }`.

- [ ] **Step 1: Escrever teste falhando** `schema.test.ts`:
  - `validateScenario({...valid, id:'AR-01', steps:[{action:'key', key:'ArrowUp'}]})` → `ok === true`.
  - `validateScenario({...sem steps})` → `ok === false` e `errors` contém `steps`.
  - `validateRunReport` aceita `targets: [{ app:'arena-robos', url:'https://x', results:[...], summary }]` e rejeita `targets: []`.
  - `validatePolicy({ minScenariosForRate: 20 })` → `ok === true`; `minApprovedRate: 2` → `ok === false`.
- [ ] **Step 2: Rodar** `npx vitest run packages/core/test/schema.test.ts` → FAIL (módulo inexistente).
- [ ] **Step 3: Implementar** `types.ts` (interfaces da spec §5, `schemaVersion: '1.1'`) e `schema.ts` com `ajv` em modo estrito; cada `validate*` retorna união discriminada, sem lançar.
- [ ] **Step 4: Rodar** o mesmo comando → PASS.
- [ ] **Step 5: Commit** `feat(core): contratos e validadores`.

### Task 3: `core` — `summarize` + `approvedRate`

**Files:**
- Create: `packages/core/src/summarize.ts`
- Test: `packages/core/test/summarize.test.ts`

**Interfaces:**
- Consumes: `ScenarioResult`.
- Produces: `summarize(results: ScenarioResult[]): RunSummary`.

- [ ] **Step 1: Escrever teste falhando:**
  - 4 resultados (`passou`, `passou`, `falhou`, `inconclusivo`) → `total 4`, `passed 2`, `failed 1`, `inconclusive 1`, `approvedRate 0.5`.
  - `summarize([])` → `total 0`, `approvedRate 0` (**não** `NaN`).
  - `erro` conta em `errors` e **não** em `passed`.
- [ ] **Step 2: Rodar** `npx vitest run packages/core/test/summarize.test.ts` → FAIL.
- [ ] **Step 3: Implementar** `summarize` com `approvedRate = total === 0 ? 0 : passed / total`.
- [ ] **Step 4: Rodar** → PASS.
- [ ] **Step 5: Commit** `feat(core): summarize e approvedRate`.

### Task 4: `core` — `evaluateGate`

**Files:**
- Create: `packages/core/src/gate.ts`
- Test: `packages/core/test/gate.test.ts`

**Interfaces:**
- Consumes: `RunReport`, `Policy`, `RunReport[]` (histórico).
- Produces: `evaluateGate(report, policy, history?): Verdict`.

- [ ] **Step 1: Escrever teste de tabela** cobrindo as 7 regras (design §6.1):
  - `critica` → `reprovado`, `blockingFindings` inclui o cenário.
  - 2 `maior` → `reprovado`; 1 `maior` → `aprovado_com_aviso`.
  - Só `menor` → `aprovado`.
  - 20 cenários, 1 falha (95%) → **não** reprovado por taxa; 20 com 2 falhas (90%) → `reprovado`.
  - 10 cenários, 1 falha (90%) → `aprovado_com_aviso` (taxa **não** avaliada).
  - `inconclusivo` isolado → `inconclusivo`; 2 seguidos (histórico) → `reprovado`.
  - Histórico vazio/curto → não quebra.
- [ ] **Step 2: Rodar** → FAIL.
- [ ] **Step 3: Implementar** na ordem determinística 1→7 do design §6.1; `reasons` sempre preenchido.
- [ ] **Step 4: Rodar** → PASS.
- [ ] **Step 5: Commit** `feat(core): quality gate por severidade`.

### Task 5: `core` — `assertAllowed`

**Files:**
- Create: `packages/core/src/allowlist.ts`
- Test: `packages/core/test/allowlist.test.ts`

**Interfaces:**
- Produces: `assertAllowed(url, environment, allowlist): void` (lança `Error` com motivo).

- [ ] **Step 1: Escrever teste falhando:**
  - `https://app.example.com/path` na allowlist de produção → não lança.
  - `http://app.example.com` produção → lança.
  - `HTTPS://APP.EXAMPLE.COM` → normaliza e aceita (ou rejeita explícito — fixar comportamento no teste).
  - `https://app.example.com.` (ponto final) → rejeita.
  - `https://user:pass@app.example.com` → rejeita.
  - `https://127.0.0.1` produção → rejeita; `http://localhost:5173` local → aceita.
- [ ] **Step 2: Rodar** → FAIL.
- [ ] **Step 3: Implementar** com `new URL`, normalização de host, checagem de credenciais e `protocol === 'https:'` em produção.
- [ ] **Step 4: Rodar** → PASS.
- [ ] **Step 5: Commit** `feat(core): allowlist HTTPS`.

### Task 6: `collector` — carregador de cenários

**Files:**
- Create: `packages/collector/src/loader.ts`
- Test: `packages/collector/test/loader.test.ts`

**Interfaces:**
- Consumes: `validateScenario`.
- Produces: `loadScenarios(dir: string): Promise<ScenarioDefinition[]>`.

- [ ] **Step 1: Escrever teste falhando** com fixtures temporárias:
  - diretório com 2 JSON válidos → retorna 2.
  - JSON inválido → rejeita com erro legível.
  - IDs duplicados → rejeita.
  - `steps: []` → rejeita.
- [ ] **Step 2: Rodar** → FAIL.
- [ ] **Step 3: Implementar** leitura + validação + checagem de unicidade.
- [ ] **Step 4: Rodar** → PASS.
- [ ] **Step 5: Commit** `feat(collector): loader de cenários`.

### Task 7: `apps/arena-robos`

**Files:**
- Create: `apps/arena-robos/index.html`, `vite.config.ts`
- Create: `apps/arena-robos/src/game.ts`, `src/render.ts`, `src/hud.ts`, `src/main.ts`, `src/styles.css`
- Test: `apps/arena-robos/test/game.test.ts`

**Interfaces:**
- Produces: `createGame(seed: number): GameState`; `step(state: GameState, input: Input): GameState`; HUD com `data-testid` **visível** (`hud-score`, `hud-position`, `hud-state`).

- [ ] **Step 1: Teste falhando** de lógica pura: `createGame(42)` é reprodutível; `step` com `ArrowRight` muda `x`; limite não deixa sair; coleta incrementa `score`.
- [ ] **Step 2: Rodar** → FAIL.
- [ ] **Step 3: Implementar** `game.ts` puro e `render.ts` (Canvas 2D), `hud.ts` (DOM), `main.ts` lendo `?seed` e `?deterministic`.
- [ ] **Step 4: Rodar** → PASS; `npm -w apps/arena-robos run build` sem erro.
- [ ] **Step 5: Commit** `feat(arena): app canvas com HUD determinística`.

### Task 8: `apps/labirinto`

**Files:**
- Create: `apps/labirinto/index.html`, `vite.config.ts`
- Create: `apps/labirinto/src/maze.ts`, `src/game.ts`, `src/render.ts`, `src/hud.ts`, `src/main.ts`, `src/styles.css`
- Test: `apps/labirinto/test/game.test.ts`

**Interfaces:**
- Produces: `createMaze(seed): Maze`; `step(state, input): GameState`; HUD `data-testid="hud-state"` (ex.: `no-labirinto`, `objetivo-alcancado`).

- [ ] **Step 1: Teste falhando:** maze reprodutível por seed; movimento bloqueado por parede; chegada ao objetivo muda `hud-state`.
- [ ] **Step 2: Rodar** → FAIL.
- [ ] **Step 3: Implementar** lógica pura + render + HUD; `?seed`/`?deterministic`.
- [ ] **Step 4: Rodar** → PASS; build ok.
- [ ] **Step 5: Commit** `feat(labirinto): app canvas com HUD determinística`.

### Task 9: `collector` — runner Playwright + evidências

**Files:**
- Create: `packages/collector/src/runner.ts`, `src/evidence.ts`, `src/index.ts`
- Test: `packages/collector/test/runner.e2e.test.ts`

**Interfaces:**
- Consumes: `CollectContext`, `assertAllowed`, `ScenarioDefinition`.
- Produces: `runScenario(ctx): Promise<ScenarioResult>`.

- [ ] **Step 1: Teste E2E falhando** (Playwright) contra app servida: cenário `AR-01` passa; app branca (fixture) → `falhou` com screenshot; falha de escrita de evidência → status ≠ `passou` e `failure.reason` presente.
- [ ] **Step 2: Rodar** → FAIL.
- [ ] **Step 3: Implementar** runner (espera por condição, retry 1× não‑crítico, timeout 60 s) e `evidence.ts` (screenshot sempre; trace/console em `falhou`/`erro`).
- [ ] **Step 4: Rodar** → PASS.
- [ ] **Step 5: Commit** `feat(collector): runner e evidências`.

### Task 10: `cli` — `collect`

**Files:**
- Create: `packages/cli/src/collect.ts`, `src/index.ts`
- Test: `packages/cli/test/collect.test.ts`

**Interfaces:**
- Consumes: `loadScenarios`, `runScenario`, `summarize`, `validateRunReport`.
- Produces: `buildRunReport(ctx): Promise<RunReport>` e binário `simuwatch collect …`.

- [ ] **Step 1: Teste falhando:** com 2 cenários mockados, gera `RunReport` com `targets[]`, `summary` coerente e válido contra schema.
- [ ] **Step 2: Rodar** → FAIL.
- [ ] **Step 3: Implementar** agrupamento por app em `TargetReport`, `runId` (timestamp+commit), `environment` por `RN‑07`.
- [ ] **Step 4: Rodar** → PASS.
- [ ] **Step 5: Commit** `feat(cli): comando collect`.

### Task 11: `cli` — `publish`

**Files:**
- Create: `packages/cli/src/publish.ts`
- Test: `packages/cli/test/publish.test.ts`

**Interfaces:**
- Consumes: `RunReport`, `Index`.
- Produces: `publishRun(report, verdict, pagesDir): Promise<Index>`.

- [ ] **Step 1: Teste falhando** com diretório temporário: grava `data/runs/<runId>.json`; `index.json` lista no máximo **30** (mais recente primeiro); screenshots copiados; execução antiga preservada.
- [ ] **Step 2: Rodar** → FAIL.
- [ ] **Step 3: Implementar** escrita imutável, poda de screenshots > 7 dias, índice limitado a 30.
- [ ] **Step 4: Rodar** → PASS.
- [ ] **Step 5: Commit** `feat(cli): publicação de runs e índice`.

### Task 12: `cli` — `build-allowlist`

**Files:**
- Create: `packages/cli/src/build-allowlist.ts`
- Test: `packages/cli/test/build-allowlist.test.ts`

**Interfaces:**
- Produces: `buildAllowlist(input): Allowlist` (válido por `validateAllowlist`).

- [ ] **Step 1: Teste falhando:** entrada com 2 hosts HTTPS + `localhost` gera `allowlist.json` válido; host HTTP público é rejeitado.
- [ ] **Step 2: Rodar** → FAIL.
- [ ] **Step 3: Implementar** geração + validação.
- [ ] **Step 4: Rodar** → PASS.
- [ ] **Step 5: Commit** `feat(cli): gerador de allowlist`.

### Task 13: `apps/dashboard`

**Files:**
- Create: `apps/dashboard/index.html`, `vite.config.ts`
- Create: `apps/dashboard/src/data.ts`, `src/filters.ts`, `src/render.ts`, `src/main.ts`, `src/styles.css`
- Test: `apps/dashboard/test/filters.test.ts`

**Interfaces:**
- Consumes: `Index`, `RunReport`.
- Produces: `isStale(generatedAt, now, maxAgeMs): boolean`; `applyFilters(runs, filters): Run[]`.

- [ ] **Step 1: Teste falhando:** `isStale` com 61 min → `true`; `applyFilters` por app/severidade/status/período.
- [ ] **Step 2: Rodar** → FAIL.
- [ ] **Step 3: Implementar** SPA com `base` do Pages, estados (saudável/degradado/reprovado/inconclusivo/sem dados), detalhe, screenshots e link de trace.
- [ ] **Step 4: Rodar** → PASS; build ok.
- [ ] **Step 5: Commit** `feat(dashboard): painel estático`.

### Task 14: Cenários essenciais + baselines

**Files:**
- Create: `scenarios/arena-robos/AR-01.json` … `AR-04.json`
- Create: `scenarios/labirinto/LB-01.json` … `LB-04.json`
- Create: `scenarios/transversais/SEM-01.json`, `VIS-01.json`
- Create: `config/policy.json`, `config/allowlist.json`, `baselines/arena-robos.png`, `baselines/labirinto.png`

**Interfaces:**
- Produces: 10 cenários válidos (`loadScenarios` retorna 10); baselines comparáveis.

- [ ] **Step 1: Teste falhando:** `loadScenarios('scenarios')` → 10; severidades conforme spec (`AR-01`/`LB-01` = `critica`).
- [ ] **Step 2: Rodar** → FAIL.
- [ ] **Step 3: Criar os 10 JSON** (passos, asserções via HUD, severidade) e `policy.json` com os padrões; gerar baselines no runner.
- [ ] **Step 4: Rodar** → PASS.
- [ ] **Step 5: Commit** `feat(scenarios): cenários essenciais e baselines`.

### Task 15: CI/CD (monitor, pages, watchdog)

**Files:**
- Create: `.github/workflows/simuwatch-monitor.yml`
- Create: `.github/workflows/simuwatch-pages.yml`
- Create: `.github/workflows/simuwatch-watchdog.yml`

**Interfaces:**
- Consumes: binários `collect` e `publish`.
- Produces: jobs com exit `0/1/2`, artefatos e publicação na subpasta.

- [ ] **Step 1: Escrever `simuwatch-monitor.yml`** com `paths`, `concurrency` (monitor por ambiente + `gh-pages-write` na publicação), checkout do `gh-pages` antes do gate, timeouts e upload de artefatos.
- [ ] **Step 2: Escrever `simuwatch-pages.yml`** publicando as 3 apps em `/ejr-pe-t16e1-fap26pi/`.
- [ ] **Step 3: Escrever `simuwatch-watchdog.yml`** lendo `data/index.json` e falhando com `generatedAt` > 60 min.
- [ ] **Step 4: Validar YAML** (`npx yaml-lint` ou parse) e testar o gate em PR (exit `0/1/2`).
- [ ] **Step 5: Commit** `ci: monitor, pages e watchdog`.

---

## Auto‑revisão do plano

- **Cobertura da spec:** RF‑01..09 (Tasks 7–8), RF‑10..16 (9), RF‑17..20 (2, 10), RF‑21..30 (4), RF‑31..38 (13), RF‑39..45 (5, 12), RF‑46..51 (15). RNFs: custo/CI (15), desempenho (9/15), acessibilidade (13), determinismo (7–9, 14).
- **Testes do Review Focus:** #1 (Task 3/4), #2 (4), #3 (5), #4 (6), #5 (9).
- **Tipos:** `RunReport.targets[]` definido na Task 2 e consumido em 9/10/11/13; `Verdict` com `inconclusivo` em 2/4/10/11/15.
- **Proporção:** passos carregam assinatura/teste; nenhuma implementação de corpo é transcrita.

## Handoff de execução

Este plano **não será executado agora**. Quando a equipe decidir implementar (e o professor liberar), escolher:

- **Subagent-driven** — um subagente por tarefa + revisor fresco (mais rigoroso).
- **Native** — execução direta por mim nesta sessão, com revisão final.

**Recomendação:** _subagent-driven_, porque as tarefas compartilham contratos (`core`) e um erro de interface propaga para coleta, CLI e painel.
