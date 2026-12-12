# Design Técnico — SimuWatch

**Versão:** 1.1 (rascunho para aprovação)
**Base:** [`prd.md`](./prd.md) · [`spec.md`](./spec.md)
**Abordagem escolhida:** _Runner declarativo + monorepo TypeScript enxuto_
**Fase atual:** somente documentação — nada deste design é implementado nesta etapa.

---

## 1. Contexto

O SimuWatch valida aplicações interativas em `<canvas>` **de fora para dentro**: um motor Playwright usa as apps como um humano (teclado/clique), confere renderização e reação dos controles, e registra evidências. O resultado vira um JSON validado, avaliado por um **Quality Gate** por severidade, e publicado num **painel estático** no GitHub Pages. Tudo serverless, custo zero.

Componentes: **2 apps-cobaia** (Arena de Robôs, Labirinto), **1 motor de coleta**, **1 núcleo puro** (contrato + gate), **1 painel**, **1 orquestração de CI/CD** e **1 gerador de allowlist**.

## 2. Objetivos técnicos e restrições

- **Determinismo** acima de esperteza: seed, `?deterministic=1` (passo‑fixo), viewport fixo, espera por condição.
- **Domínio puro** (gate, severidade, schema) sem navegador — testável em milissegundos.
- **Extensibilidade por dados**: novo cenário = novo arquivo de definição.
- **Custo zero**: GitHub Actions + Pages; sem servidor; sem segredo no cliente.
- **Segurança por desenho**: allowlist estrita, HTTPS, sem PII, sem acesso ao código do alvo.
- **Restrição de monorepo:** a raiz do Git contém as pastas das 4 equipes. Workflows **na raiz** (`.github/workflows/`), escopados por `paths` e `working-directory`. O projeto vive em `ejr-pe-t16e1-fap26pi/`.
- **Pages compartilhado:** **um site por repositório**. Decisão: **branch `gh-pages` com uma subpasta por equipe**. Cada equipe grava só na sua subpasta; nenhuma sobrescreve a outra.

## 3. Alternativas consideradas

| Abordagem | Prós | Contras | Decisão |
|---|---|---|---|
| **Runner declarativo + monorepo** | Extensível por dados; núcleo puro; CI em destaque | Mais tooling | ✅ **Escolhida** |
| Suíte Playwright à mão + repo flat | Começa rápido | Novo cenário = código; gate acoplado | ❌ Plano B |
| Painel Next.js + API | Mais “completo” | Servidor/SSR; quebra custo zero | ❌ Descartada |

**Pages:** subpasta no site compartilhado (branch `gh-pages`) ✅ · branch por equipe ❌ (Pages serve um branch só) · repositório próprio ⏳ (mais limpo, mas fora do repo do PI).

## 4. Arquitetura

```
┌──────────────────────────────────────────────────────────────────┐
│ GitHub Actions (orquestração)                                    │
│  cron */30 · push · PR · manual · concurrency · timeouts         │
└───────────────┬──────────────────────────────────────────────────┘
                │ dispara
                ▼
┌──────────────────────────┐      lê       ┌────────────────────────┐
│ collector (Playwright)   │◄──────────────│ scenarios/*.json       │
│  interpreta cenários     │               │ allowlist.json         │
│  lê canvas + HUD em DOM  │               │ policy.json            │
│  captura evidências      │               └────────────────────────┘
└──────────────┬───────────┘
               │ TargetReport[]
               ▼
┌──────────────────────────┐    valida     ┌────────────────────────┐
│ core: RunReport          │──────────────►│ JSON Schema (Ajv)      │
└──────────────┬───────────┘               └────────────────────────┘
               │ RunReport + histórico
               ▼
┌──────────────────────────┐    veredito   ┌────────────────────────┐
│ core: evaluateGate       │──────────────►│ CI exit 0/1/2          │
│ (puro, sem I/O)          │               └────────────────────────┘
└──────────────┬───────────┘
               │ RunReport + Verdict
               ▼
┌──────────────────────────┐   publica     ┌────────────────────────┐
│ publisher                │──────────────►│ gh-pages               │
│ run + screenshots + index│               │ /<equipe>/data/...     │
└──────────────────────────┘               │ /<equipe>/apps/...     │
                                           └───────────┬────────────┘
                                                       │ serve
                                                       ▼
                                           ┌────────────────────────┐
                                           │ dashboard (static SPA) │
                                           │ status · filtros ·     │
                                           │ evidências · defasagem │
                                           └────────────────────────┘
```

### 4.1 Fluxo de uma execução de produção

1. Valida `allowlist`, `policy` e cenários contra schema.
2. **Checkout do `gh-pages`** e leitura do histórico recente do alvo (necessário para RF‑27).
3. `collector` executa cada cenário com seed/`deterministic`.
4. `core` monta e valida o `RunReport` com `targets[]`.
5. `core.evaluateGate(report, policy, history)` → `Verdict`.
6. `publisher` grava `data/runs/<runId>.json`, screenshots, regenera `data/index.json` e faz push no `gh-pages`.
7. Job sai `0` (aprovado/aviso), `1` (reprovado) ou `2` (inconclusivo).

## 5. Estrutura do repositório

```
<raiz do repositório>/
├─ .github/workflows/
│  ├─ simuwatch-monitor.yml      # agenda/push/PR/manual + gate
│  ├─ simuwatch-pages.yml        # publica apps + dashboard na subpasta
│  └─ simuwatch-watchdog.yml     # verifica defasagem (RNF-09)
└─ ejr-pe-t16e1-fap26pi/
   ├─ sdd/
   │  ├─ prd.md · spec.md · design.md
   │  ├─ plan.md · tasks.md
   │  └─ AGENTS.md
   ├─ package.json               # npm workspaces
   ├─ tsconfig.base.json
   ├─ apps/
   │  ├─ arena-robos/            # Vite + TS + Canvas 2D API + HUD em DOM
   │  ├─ labirinto/              # Vite + TS + Canvas 2D API + HUD em DOM
   │  └─ dashboard/              # Vite + TS (SPA estática)
   ├─ packages/
   │  ├─ core/                   # report, severity, gate, schema, allowlist
   │  ├─ collector/              # runner Playwright, loader, evidências
   │  └─ cli/                    # binários: collect, build-allowlist
   ├─ scenarios/
   │  ├─ arena-robos/*.json
   │  ├─ labirinto/*.json
   │  └─ transversais/*.json     # SEM-01, VIS-01
   ├─ config/
   │  ├─ allowlist.json
   │  └─ policy.json
   └─ baselines/                 # screenshots de referência (VIS-01)
```

**Divisão:** `core` não depende de Playwright/DOM; `collector` depende de `core`; apps não dependem do monitoramento; `dashboard` consome só JSON publicado.

## 6. Módulos e interfaces

### 6.1 `@simuwatch/core` — domínio puro

```ts
export type Severity = 'critica' | 'maior' | 'menor';
export type RunStatus = 'passou' | 'falhou' | 'erro' | 'inconclusivo';
export type VerdictStatus = 'aprovado' | 'aprovado_com_aviso' | 'reprovado' | 'inconclusivo';

export interface ScenarioDefinition { /* spec §5.1 */ }
export interface ScenarioResult { /* spec §5.4 */ }
export interface TargetReport { app: string; url: string; results: ScenarioResult[]; summary: RunSummary }
export interface RunReport { /* spec §5.2, com targets: TargetReport[] */ }
export interface RunSummary { /* spec §5.5 */ }
export interface Policy { /* spec §5.6 */ }
export interface Verdict { /* spec §5.7 */ }
export interface Allowlist { /* spec §5.8 */ }
export interface Index { /* spec §5.9 */ }

// Validação (nunca lança em fluxo normal)
export function validateRunReport(input: unknown): { ok: true; value: RunReport } | { ok: false; errors: string[] };
export function validatePolicy(input: unknown): { ok: true; value: Policy } | { ok: false; errors: string[] };
export function validateScenario(input: unknown): { ok: true; value: ScenarioDefinition } | { ok: false; errors: string[] };
export function validateAllowlist(input: unknown): { ok: true; value: Allowlist } | { ok: false; errors: string[] };

// Domínio
export function summarize(results: ScenarioResult[]): RunSummary;
export function evaluateGate(report: RunReport, policy: Policy, history?: RunReport[]): Verdict;

// Segurança
export function assertAllowed(url: string, environment: 'local' | 'producao', allowlist: Allowlist): void;
```

**Ordem de decisão do `evaluateGate`** (determinística):
1. Falha `critica` → `reprovado`.
2. `≥ maxMajorFailures + 1` falhas `maior` → `reprovado`.
3. `total aplicável ≥ minScenariosForRate` **e** `approvedRate < minApprovedRate` → `reprovado`.
4. `inconclusivo` atual **e** anterior consecutivo → `reprovado`.
5. `inconclusivo` atual isolado → `inconclusivo`.
6. Exatamente 1 `maior` → `aprovado_com_aviso`.
7. Caso contrário → `aprovado`.

### 6.2 `@simuwatch/collector` — execução

```ts
export interface CollectContext {
  scenario: ScenarioDefinition;
  baseUrl: string;
  environment: 'local' | 'producao';
  allowlist: Allowlist;
  outputDir: string;
  seed?: number;
  deterministic?: boolean;
}
export interface Collector { runScenario(ctx: CollectContext): Promise<ScenarioResult>; }
```

Responsabilidades: carregar cenários; `assertAllowed` **antes** do navegador; dirigir o Playwright (canvas + HUD em DOM); aplicar retry/timeout; gravar evidências; montar `TargetReport[]`.

### 6.3 `@simuwatch/cli`

```text
simuwatch collect --scenarios <dir> --base-url <url> --env <local|producao> --out <dir> --trigger <gatilho> [--publish]
simuwatch build-allowlist --from <arquivo> --out config/allowlist.json
```

### 6.4 Apps-cobaia

- Vite + TypeScript + **Canvas 2D API puro** para o jogo.
- **HUD em DOM** visível: score, posição, estado, objetivo (lido por texto/localizador).
- `?seed=` e `?deterministic=1` (renderiza N frames por input e pausa).
- `prefers-reduced-motion` respeitado; **sem** `window.__test`.

### 6.5 `apps/dashboard`

- Vite + TS, SPA estática; `base` = `/<repo>/ejr-pe-t16e1-fap26pi/`.
- Lê `data/index.json` e `data/runs/<runId>.json` (same‑origin).
- Estados: saudável, degradado, reprovado, inconclusivo, sem dados.
- Acessível: contraste AA, foco visível, teclado.

### 6.6 Configuração e cenários

- `allowlist.json`, `policy.json`, cenários e baselines versionados (revisão por PR).
- `scenarios/` é a superfície de extensão; `SEM-01`/`VIS-01` rodam nas duas apps.

## 7. Decisões de tecnologia (ADRs)

| ADR | Decisão | Alternativas | Motivo |
|---|---|---|---|
| **001** | Runner **declarativo** + monorepo npm workspaces | Suíte à mão / flat | Extensibilidade por dados; núcleo puro; CI em destaque. |
| **002** | **Canvas 2D API puro** | Phaser, PixiJS | Menos deps, determinismo, didática caixa‑preta. |
| **003** | Painel **Vite + TS sem framework** | Astro, Next.js | Estático, zero backend; Next descartado (SSR). |
| **004** | Histórico em **branch `gh-pages`** | Artifact, API | JSON same‑origin; imutável; sem token no cliente. |
| **005** | **Vitest** + **Playwright** | Jest, Cypress | TS nativo; Playwright já é o motor. |
| **006** | **Ajv** para JSON Schema | Zod, manual | Padrão; schema versionável. |
| **007** | Workflows na **raiz** com `paths`/`working-directory` | Workflow na subpasta | GitHub exige `.github/workflows` na raiz. |
| **008** | `localhost` só em `environment=local` | HTTPS universal | Testa build local; produção HTTPS. |
| **009** | **HUD em DOM** para observar estado | Pixels | Robusto e acessível; sem hooks de teste. |
| **010** | Taxa só com **≥ 20 cenários** | Taxa sempre | Evita 1 falha = 90% e torna "1 maior = aviso" possível. |
| **011** | **`targets[]`** no RunReport | 1 report por app | Uma execução cobre as 2 apps com um contrato. |
| **012** | Pages em **subpasta por equipe** (branch) | Branch/repo por equipe | Um site por repo; evita sobrescrita. |

**Versões:** Node **22 LTS**, npm workspaces, TypeScript estrito.

## 8. Publicação e histórico

- **Fonte do Pages:** branch **`gh-pages`** (root). Site: `https://apontiacademy.github.io/projetoIntegrador-pe-16-fap/`.
- **Subpasta da equipe:** `/ejr-pe-t16e1-fap26pi/`.
  ```
  /ejr-pe-t16e1-fap26pi/            → dashboard
  /ejr-pe-t16e1-fap26pi/arena-robos/ → app Arena
  /ejr-pe-t16e1-fap26pi/labirinto/   → app Labirinto
  /ejr-pe-t16e1-fap26pi/data/index.json
  /ejr-pe-t16e1-fap26pi/data/runs/*.json
  /ejr-pe-t16e1-fap26pi/evidence/<runId>/*.png
  ```
- **Escrita:** checkout da `gh-pages`, grava só a própria subpasta, `git pull --rebase` + retry; `concurrency: gh-pages-write` **global** serializa as publicações das equipes.
- **Imutabilidade:** `runId` nunca é sobrescrito; correção gera nova execução.
- **Retenção (RN‑08):** JSON permanente; screenshots por **7 dias**; traces como artefato do Actions por **30 dias**.
- **Índice:** `data/index.json` guarda as **últimas 30** execuções de produção; runs completos permanecem em `data/runs/`.

## 9. Orquestração CI/CD

**`simuwatch-monitor.yml`**
- Gatilhos: `schedule` (`*/30 * * * *`), `push`, `pull_request`, `workflow_dispatch`.
- `paths`: `ejr-pe-t16e1-fap26pi/**`, `.github/workflows/simuwatch-*.yml`.
- `concurrency`: monitor por ambiente; publicação no grupo global `gh-pages-write`.
- Ordem: install → build → (PR: servir local / produção: URLs do Pages) → checkout `gh-pages` (histórico) → collect → validar → gate → publicar (só produção/`publish=true`) → artefatos.
- Timeouts: cenário 60 s; execução 10 min.
- Permissões mínimas: `contents: write` só no job de publicação.
- Saída: `0/1/2`.

**`simuwatch-pages.yml`**
- Build das 3 apps; publica em `/ejr-pe-t16e1-fap26pi/` via `gh-pages`.

**`simuwatch-watchdog.yml`**
- Agenda própria; lê `data/index.json` e falha se `generatedAt` > 60 min. Nota: se o Actions estiver desativado, o watchdog também não roda — mitigação é a notificação de falha do GitHub e o indicador de defasagem no painel.

## 10. Segurança

- `assertAllowed` **antes** de qualquer navegador; HTTP público/origem desconhecida abortam.
- Nenhum segredo em asset público; `GITHUB_TOKEN` só no workflow.
- Sem PII; dados de teste fictícios.
- Sem dependência do código do alvo.
- Permissões mínimas; actions referenciadas de forma estável; `pull_request` de fork não publica.

## 11. Determinismo e anti‑flakiness

- `?seed=` + `?deterministic=1` (passo‑fixo), viewport fixo, `prefers-reduced-motion`.
- Espera por condição (`expect.poll`/locator), nunca `sleep`.
- 1 retry controlado e registrado.
- `VIS-01`: baseline gerada no runner Linux; limiar de **0,1%** de pixels diferentes.

## 12. Observabilidade do observador

- `Index.generatedAt` + defasagem > 60 min no painel (RF‑32).
- `inconclusivo` nunca aprova; 2 consecutivos → `reprovado` (RF‑27).
- Workflow watchdog separado (RNF‑09); limitação documentada em §9.

## 13. Estratégia de testes

| Camada | O que testa | Ferramenta |
|---|---|---|
| Unit | `evaluateGate` (tabela das 7 regras, incluindo `minScenariosForRate`), `summarize`, validadores, `assertAllowed` | Vitest |
| Contrato | `RunReport`/`TargetReport`/`Policy`/`Scenario`/`Allowlist`; `Index` | Vitest + Ajv |
| E2E | `collector` contra as 2 apps (HUD + canvas) com seed; falha injetada gera evidência e reprova | Playwright |
| Integração CI | Exit `0/1/2`, timeout, concorrência, RN‑07 | workflow em PR |

**Fixtures:** apps servidas localmente; **golden JSON** para contratos. TDD começa por `core`.

## 14. Riscos e mitigação

| Risco | Impacto | Mitigação |
|---|---|---|
| Flakiness de canvas | Falso positivo | Seed/`deterministic`, viewport fixo, espera por condição, retry registrado, limiar 0,1%. |
| `gh-pages` compartilhado | Conflito de push | Subpasta por equipe + `git pull --rebase` + `concurrency: gh-pages-write`. |
| Workflows na raiz | Conflito entre equipes | `paths` + `working-directory` + prefixo `simuwatch-`. |
| Crescimento do `gh-pages` | Repo pesado | Só JSON + screenshots de 7 dias; traces em artefato. |
| Minutos de Actions | Limite | Suíte < 5 min; cache; concorrência. |
| Pages indisponível | Inconclusivo | Estado explícito; nunca “verde falso”. |
| Diff visual entre SOs | Instável | Baselines no mesmo runner Linux; tolerância. |
| Actions desativado por inatividade | Watchdog também para | Notificação de falha + defasagem no painel. |

## 15. O que fica para o plano (`plan.md`)

O plano detalha, em tarefas pequenas com TDD: nomes exatos de arquivos, assinaturas, testes por comportamento, comandos de verificação e commits. **Nada é implementado antes da aprovação deste design.**
