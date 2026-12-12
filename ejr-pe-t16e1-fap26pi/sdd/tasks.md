# Tasks — SimuWatch

Backlog acionável derivado do [`plan.md`](./plan.md). O plano tem o **como** (passos TDD); aqui está o **quê**, em ordem de execução, com dependências e critério de aceite.

**Fase atual:** documentação. Nenhuma tarefa abaixo está implementada.
**Status:** `[ ]` pendente · `[~]` em andamento · `[x]` concluída
**Legenda de ID:** `T-NN` (tarefa) · `E-N` (épico)

---

## Visão por épico

| Épico | Tema | Tarefas | Depende de |
|---|---|---|---|
| **E-0** | Fundação | T-01 | — |
| **E-1** | Núcleo puro (`core`) | T-02, T-03, T-04, T-05 | E-0 |
| **E-2** | Apps-cobaia | T-07, T-08 | E-0 |
| **E-3** | Coleta | T-06, T-09 | E-1, E-2 |
| **E-4** | Orquestração (CLI) | T-10, T-11, T-12 | E-1, E-3 |
| **E-5** | Painel | T-13 | E-1, E-4 |
| **E-6** | Cenários e evidências | T-14 | E-2, E-3 |
| **E-7** | CI/CD | T-15 | E-4, E-5, E-6 |

## Ordem de execução (grafo)

```
T-01
 ├─► T-02 ─► T-03 ─► T-04 ─► T-05 ─┐
 │                                  ├─► T-06 ─► T-09 ─► T-10 ─► T-11 ─► T-13
 ├─► T-07 ─► T-08 ─────────────────┘         │                    │
 │                                            └─► T-12 ────────────┤
 └─► T-14 (após T-07/T-08/T-09) ──────────────────────────────────►┴─► T-15
```

---

## E-0 · Fundação

- [ ] **T-01 — Scaffold do monorepo**
  - **Entrega:** npm workspaces (`packages/*`, `apps/*`), `tsconfig` estrito, Vitest, deps instaladas.
  - **Aceite:** `npm ls --depth=0` sem erro; `npx tsc -v` OK; `.gitignore` cobre `node_modules/`, `dist/`.
  - **Plano:** Task 1.

## E-1 · Núcleo puro

- [ ] **T-02 — Contratos + validadores**
  - **Entrega:** tipos da spec §5 e `validate*` com Ajv.
  - **Aceite:** aceita válidos, rejeita inválidos com `errors`; nunca lança em fluxo normal.
  - **Plano:** Task 2.

- [ ] **T-03 — `summarize`**
  - **Entrega:** contagens + `approvedRate`.
  - **Aceite:** lista vazia → `approvedRate 0` (não `NaN`); `erro` não conta como `passed`.
  - **Plano:** Task 3.

- [ ] **T-04 — `evaluateGate`**
  - **Entrega:** veredito por severidade + histórico.
  - **Aceite:** 7 regras cobertas; taxa só com ≥ 20 cenários; `inconclusivo` isolado ≠ `reprovado`.
  - **Plano:** Task 4.

- [ ] **T-05 — `assertAllowed`**
  - **Entrega:** validação de URL/ambiente.
  - **Aceite:** produção exige HTTPS; `localhost` só local; rejeita credenciais/ponto final/host desconhecido.
  - **Plano:** Task 5.

## E-2 · Apps-cobaia

- [ ] **T-07 — Arena de Robôs**
  - **Entrega:** app Vite + Canvas 2D + HUD em DOM + seed/`deterministic`.
  - **Aceite:** lógica pura testada; build ok; sem `window.__test`.
  - **Plano:** Task 7.

- [ ] **T-08 — Labirinto**
  - **Entrega:** app Vite + Canvas 2D + HUD em DOM + seed/`deterministic`.
  - **Aceite:** colisão e objetivo testados; build ok.
  - **Plano:** Task 8.

## E-3 · Coleta

- [ ] **T-06 — Carregador de cenários**
  - **Entrega:** `loadScenarios(dir)`.
  - **Aceite:** rejeita inválido, duplicado e `steps` vazio.
  - **Plano:** Task 6.

- [ ] **T-09 — Runner + evidências**
  - **Entrega:** `runScenario` com Playwright.
  - **Aceite:** passa/falha corretamente; screenshot sempre; trace/console em falha; escrita de evidência falha → não `passou`.
  - **Plano:** Task 9.

## E-4 · Orquestração (CLI)

- [ ] **T-10 — `collect`**
  - **Entrega:** `RunReport` com `targets[]`.
  - **Aceite:** relatório válido contra schema; `runId` único; `environment` por gatilho.
  - **Plano:** Task 10.

- [ ] **T-11 — `publish`**
  - **Entrega:** run imutável + screenshots + índice.
  - **Aceite:** índice com 30; screenshots 7 dias; histórico preservado.
  - **Plano:** Task 11.

- [ ] **T-12 — `build-allowlist`**
  - **Entrega:** gerador de `allowlist.json`.
  - **Aceite:** saída válida; host HTTP público rejeitado.
  - **Plano:** Task 12.

## E-5 · Painel

- [ ] **T-13 — Dashboard**
  - **Entrega:** SPA estática com status, filtros, detalhe, evidências e defasagem.
  - **Aceite:** estados corretos; `isStale` > 60 min; navegável por teclado; build ok.
  - **Plano:** Task 13.

## E-6 · Cenários e evidências

- [ ] **T-14 — Cenários essenciais + baselines**
  - **Entrega:** 10 cenários (`AR‑01..04`, `LB‑01..04`, `SEM‑01`, `VIS‑01`), `policy.json`, `allowlist.json`, baselines.
  - **Aceite:** `loadScenarios` retorna 10; severidades conforme spec; `VIS‑01` com limiar 0,1%.
  - **Plano:** Task 14.

## E-7 · CI/CD

- [ ] **T-15 — Workflows**
  - **Entrega:** `simuwatch-monitor.yml`, `simuwatch-pages.yml`, `simuwatch-watchdog.yml`.
  - **Aceite:** exit `0/1/2`; `concurrency: gh-pages-write`; `paths` da equipe; publicação na subpasta; watchdog > 60 min falha.
  - **Plano:** Task 15.

---

## Definition of Done (por tarefa)

- Teste escrito **antes** da implementação e visto falhar.
- Teste passa; nenhum teste anterior quebrou.
- Sem `sleep` fixo; sem `window.__test`.
- Nomes de código em inglês; textos de UI em pt‑BR.
- Commit pequeno e descritivo.
- Documento atualizado se o contrato mudou (`spec.md`/`design.md`).

## Definition of Done (MVP)

- [ ] 10 cenários essenciais verdes nas 2 apps.
- [ ] Gate reproduz todas as regras (incl. `minScenariosForRate`).
- [ ] Painel publicado na subpasta com evidências e defasagem.
- [ ] Cron 30 min + push/PR/manual com RN‑07.
- [ ] Allowlist bloqueia HTTP público/origem desconhecida.
- [ ] Custo recorrente zero.
- [ ] Infraestrutura nunca resulta em `aprovado`.
