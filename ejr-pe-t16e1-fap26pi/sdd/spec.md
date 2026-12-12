# Especificação — SimuWatch

**Versão:** 1.1 (rascunho para aprovação)
**Base:** [`prd.md`](./prd.md)
**Escopo deste documento:** o **comportamento observável e testável** do sistema. Arquitetura, tecnologia e estrutura de código ficam em [`design.md`](./design.md).

**Convenções**
- `RF` = requisito funcional · `RNF` = requisito não funcional · `RN` = regra de negócio · `CA` = critério de aceite.
- **DEVE** = obrigatório · **PODE** = opcional · **NÃO DEVE** = proibido.
- Status de execução: `passou` · `falhou` · `erro` · `inconclusivo`.
- Veredito: `aprovado` · `aprovado_com_aviso` · `reprovado` · `inconclusivo`.
- Severidade: `critica` · `maior` · `menor`.
- Datas em **UTC** na persistência; o painel exibe no fuso do navegador.

---

## 1. Atores

| Ator | Papel |
|---|---|
| **Operador** | Acompanha saúde pelo painel e interpreta o veredito. |
| **QA** | Define e mantém cenários, severidades e limiares. |
| **Desenvolvedor** | Mantém as aplicações-cobaia e usa a evidência para corrigir. |
| **Administrador** | Mantém allowlist, permissões e segurança. |
| **Pipeline** | Executa coleta e aplica o Quality Gate na esteira. |

## 2. Requisitos funcionais

### 2.1 Aplicações-cobaia (`apps`)

- **RF-01 — Render inicial (Arena de Robôs).** A Arena DEVE renderizar um canvas não vazio em até 3 s.
  - CA: screenshot não monocromático; cenário `AR-01` = `passou`.
- **RF-02 — Controle por teclado (Arena).** A Arena DEVE mover o robô ao receber teclas de direção.
  - CA: o HUD reflete nova posição; `AR-02` = `passou`.
- **RF-03 — Progressão de estado (Arena).** A Arena DEVE atualizar score/estado ao coletar item/concluir ação.
  - CA: score/estado no HUD antes ≠ depois; `AR-03` = `passou`.
- **RF-04 — Limites (Arena).** O robô NÃO DEVE sair da área jogável.
  - CA: posição no HUD permanece dentro dos limites; `AR-04` = `passou`.
- **RF-05 — Render inicial (Labirinto).** O Labirinto DEVE renderizar um canvas não vazio em até 3 s.
  - CA: `LB-01` = `passou`.
- **RF-06 — Movimentação (Labirinto).** O Labirinto DEVE mover o jogador conforme o input.
  - CA: `LB-02` = `passou`.
- **RF-07 — Colisão e objetivo (Labirinto).** O Labirinto DEVE impedir atravessar paredes e registrar a chegada ao objetivo.
  - CA: `LB-03` (colisão) e `LB-04` (objetivo) = `passou`.
- **RF-08 — HUD observável.** As duas apps DEVEM expor seu estado numa **barra de status visível em DOM** (score, posição, estado, objetivo), tratada como UI real — **sem** `window.__test`/API de teste.
  - CA: o motor lê o estado por texto/localizador visível, sem ganchos internos.
- **RF-09 — Determinismo.** As apps DEVEM aceitar `?seed=<inteiro>` e `?deterministic=1` (modo passo‑fixo: renderiza N frames por input e pausa), produzindo o mesmo estado para a mesma seed.
  - CA: duas execuções com a mesma seed/`deterministic` geram screenshots equivalentes dentro do limiar visual.

### 2.2 Coleta (`collector`)

- **RF-10 — Execução declarativa.** O motor DEVE executar cenários definidos como dados (passos/asserções), sem código por cenário.
- **RF-11 — Evidência de sucesso.** Toda execução DEVE capturar ao menos 1 screenshot do estado final.
- **RF-12 — Evidência de falha.** Em `falhou` ou `erro`, DEVE capturar screenshot, log de console e trace.
- **RF-13 — Espera por condição.** O motor DEVE esperar por condição observável, NUNCA por `sleep` fixo.
- **RF-14 — Retry controlado.** Em falha de severidade ≠ `critica`, PODE repetir **1 vez**, registrando as tentativas.
- **RF-15 — Timeout por cenário.** Timeout padrão de **60 s** (configurável); excedeu → `falhou`.
- **RF-16 — Falha do motor.** Se não for possível medir (browser/rede/build/config), o cenário DEVE ser `inconclusivo` — nunca `passou`.

### 2.3 Resultado e contrato (`core`)

- **RF-17 — RunReport.** Toda execução DEVE gerar um `RunReport` cobrindo **todos os alvos** executados (`targets[]`).
- **RF-18 — Validação de schema.** `RunReport`, `Policy`, `ScenarioDefinition` e `Allowlist` DEVEM ser validados contra JSON Schema antes de uso/publicação.
- **RF-19 — Entrada inválida.** Documento inválido DEVE ser rejeitado e a execução vira `inconclusivo` com motivo legível.
- **RF-20 — Histórico imutável.** Execuções passadas NÃO DEVEM ser alteradas; `runId` é único e permanente.

### 2.4 Quality Gate (`core`)

- **RF-21 — Avaliação por política.** O gate DEVE avaliar `RunReport` + `Policy` (+ histórico recente do alvo) e produzir `Veredito`.
- **RF-22 — Crítica bloqueia.** Qualquer falha `critica` DEVE reprovar.
- **RF-23 — Maiores acumuladas.** **2 ou mais** falhas `maior` na mesma execução DEVEM reprovar.
- **RF-24 — Taxa mínima (amostra grande).** Quando a execução tiver **≥ 20 cenários aplicáveis**, taxa de aprovação **< 95%** DEVE reprovar. Abaixo de 20, a regra de taxa **não é avaliada**.
- **RF-25 — Falha maior isolada.** Exatamente **1** falha `maior`, sem crítica e sem bloqueio de taxa, DEVE resultar em `aprovado_com_aviso`.
- **RF-26 — Menores.** Falhas `menor` NUNCA bloqueiam; aparecem no painel/veredito.
- **RF-27 — Gate cego.** **2 execuções `inconclusivo` consecutivas** do mesmo alvo DEVEM reprovar até intervenção.
- **RF-28 — Primeira inconclusiva.** Uma execução `inconclusivo` isolada DEVE resultar em veredito `inconclusivo` (não aprova, não reprova).
- **RF-29 — Motivos.** Todo veredito DEVE listar motivos legíveis e achados bloqueantes.
- **RF-30 — Saída da esteira.** Código de saída: `0` aprovado/aviso · `1` reprovado · `2` inconclusivo (também falha a esteira).

### 2.5 Painel (`dashboard`)

- **RF-31 — Status atual.** DEVE mostrar o status mais recente de **execuções de produção** e o veredito.
- **RF-32 — Defasagem.** DEVE indicar "sem dados recentes" quando a última execução de produção tiver mais de **60 min**.
- **RF-33 — Filtros.** DEVE filtrar por app, severidade, status e período.
- **RF-34 — Detalhe.** DEVE abrir o detalhe do cenário com passos, duração e motivo.
- **RF-35 — Evidências.** DEVE exibir screenshots publicados e oferecer link para o trace/console (artefato do Actions, que pode exigir login do GitHub).
- **RF-36 — Histórico.** DEVE listar as últimas execuções (mais recente primeiro).
- **RF-37 — Responsivo.** DEVE ser utilizável em telas de 360 px.
- **RF-38 — Estático.** DEVE funcionar sem backend e sem login no próprio painel.

### 2.6 Allowlist e segurança

- **RF-39 — Allowlist.** O motor DEVE testar apenas origens presentes na allowlist.
- **RF-40 — HTTPS.** Alvos públicos DEVEM ser HTTPS; `http://localhost`/`127.0.0.1` é exceção **somente** em `environment=local`.
- **RF-41 — Recusa.** Origem fora da allowlist (ou HTTP público) DEVE ser recusada antes de abrir o navegador.
- **RF-42 — Gerador.** DEVE existir gerador (CLI e/ou visual) que produza `allowlist.json` válido.
- **RF-43 — Sem segredos no front.** Nenhum token/segredo em painel ou asset público.
- **RF-44 — Sem PII.** NÃO DEVE coletar dados pessoais; entradas de teste fictícias.
- **RF-45 — Sem código-fonte.** A coleta NÃO DEVE depender do código das apps monitoradas.

### 2.7 Automação e operação

- **RF-46 — Cadência.** Coleta por agenda a cada **30 min**.
- **RF-47 — Gatilhos.** DEVE rodar em `push`, `pull request` e manual; PODE rodar cenário isolado.
- **RF-48 — Concorrência.** Execuções sobrepostas NÃO DEVEM disputar publicação; a mais nova substitui a pendente.
- **RF-49 — Timeout total.** Execução total com timeout padrão de **10 min**.
- **RF-50 — Retenção.** Artefatos pesados (traces) com retenção de **30 dias**; JSON e screenshots com política própria (RN‑08).
- **RF-51 — Publicação.** Painel atualizado em até **5 min** após execução de produção.

## 3. Requisitos não funcionais

- **RNF-01 — Custo zero.** Operação recorrente sem servidor e sem custo fixo.
- **RNF-02 — Desempenho.** Suíte completa < **5 min**.
- **RNF-03 — Estabilidade.** Flakiness < **2%** por execução.
- **RNF-04 — Atualização.** Painel reflete a execução em < **5 min**.
- **RNF-05 — Acessibilidade.** Contraste AA, navegação por teclado, texto alternativo nas imagens.
- **RNF-06 — Portabilidade.** Node **22 LTS**; build reprodutível em Linux e Windows.
- **RNF-07 — Manutenibilidade.** Domínio (gate, schema, severidade) puro e testável sem navegador.
- **RNF-08 — Segurança.** Workflows com permissões mínimas; nenhum segredo em código.
- **RNF-09 — Observabilidade do observador.** Sinalizar quando o próprio monitoramento parar (workflow watchdog próprio).
- **RNF-10 — Idioma.** Interface e documentação em pt‑BR; identificadores de código em inglês.

## 4. Regras de negócio

- **RN-01 — Mapa de severidade.** `critica`: impede o uso · `maior`: função central degradada · `menor`: cosmético.
- **RN-02 — Política padrão:** `blockOnCritical = true` · `maxMajorFailures = 1` (2+ bloqueia) · `minApprovedRate = 0.95` · `minScenariosForRate = 20` · `maxConsecutiveInconclusive = 2`.
- **RN-03 — Taxa.** `aprovados / total aplicáveis`; `inconclusivo` conta como **não aprovado**; a regra só é avaliada com **≥ 20** cenários aplicáveis (senão 1 falha já daria 90% e o "1 maior = aviso" nunca ocorreria).
- **RN-04 — Consecutivas.** Comparação por alvo, em ordem de execuções agendadas de produção.
- **RN-05 — Exceção local.** `localhost` só em `environment=local`; agenda/produção usam HTTPS.
- **RN-06 — Retry.** Máx. 1; só severidade ≠ `critica`; sempre registrado.
- **RN-07 — Gatilho → ambiente:** `schedule` e `push` em `producao` (publicam e entram no histórico/painel); `pull_request` em `local` (não publicam; servem só de gate de merge); `manual` em `local` por padrão (publica apenas com `publish=true` explícito).
- **RN-08 — Publicação de evidência:** screenshots publicados no Pages para as **últimas 7 dias**; traces ficam como artefato do Actions (30 dias, pode exigir login); JSON permanente.
- **RN-09 — Falha vs erro:** `falhou` = asserção contrariada (severidade aplica); `erro` = exceção inesperada com app alcançável (conta como falha, severidade aplica); `inconclusivo` = não foi possível medir.

## 5. Contratos de dados (conceituais)

### 5.1 `ScenarioDefinition`
| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `id` | string | sim | único (`AR-01`, `LB-02`, `SEM-01`, `VIS-01`…) |
| `app` | `arena-robos` \| `labirinto` \| `ambos` | sim | — |
| `description` | string | sim | legível |
| `severity` | `critica` \| `maior` \| `menor` | sim | RN‑01 |
| `steps` | lista de passos | sim | ≥ 1 |
| `timeoutMs` | inteiro | não | 60000 |
| `seed` | inteiro | não | reprodutibilidade |

### 5.2 `RunReport`
| Campo | Tipo | Regra |
|---|---|---|
| `runId` | string | único (timestamp + commit) |
| `schemaVersion` | string | `1.1` |
| `timestamp` | string | ISO‑8601 UTC |
| `trigger` | `agendada`\|`push`\|`pull_request`\|`manual` | RN‑07 |
| `environment` | `local`\|`producao` | RN‑05/07 |
| `commit` | string | SHA curto |
| `targets` | lista de `TargetReport` | ≥ 1 |
| `summary` | `RunSummary` | agregado de todos os alvos |

### 5.3 `TargetReport`
`app` · `url` · `results: ScenarioResult[]` · `summary: RunSummary`

### 5.4 `ScenarioResult`
`scenarioId` · `severity` · `status` · `durationMs` · `attempts` · `failure?{ reason, stepIndex }` · `consoleErrors[]` · `evidence{ screenshot?, trace? }` · `seed?`

### 5.5 `RunSummary`
`total` · `passed` · `failed` · `errors` · `inconclusive` · `approvedRate` (0–1)

### 5.6 `Policy`
`blockOnCritical` (true) · `maxMajorFailures` (1) · `minApprovedRate` (0.95) · `minScenariosForRate` (20) · `maxConsecutiveInconclusive` (2)

### 5.7 `Verdict`
`status`: `aprovado` \| `aprovado_com_aviso` \| `reprovado` \| `inconclusivo` · `reasons: string[]` · `blockingFindings: string[]`

### 5.8 `Allowlist`
`environments.local{ allowHttpLocalhost: true, hosts: string[] }` · `environments.producao{ hosts: string[] }`

### 5.9 `Index`
`generatedAt` · `runs: [{ runId, timestamp, environment, verdict, summary, apps }]` (últimas **30** execuções de produção)

## 6. Fluxos

### 6.1 Execução de produção (feliz)
1. Agenda/push dispara o workflow.
2. Valida `allowlist`, `policy` e cenários contra schema.
3. Faz checkout do `gh-pages` e lê o histórico recente do alvo.
4. Executa cada cenário (seed + `deterministic`), capturando evidência.
5. Monta e valida o `RunReport`.
6. `evaluateGate(report, policy, history)` → `Veredito`.
7. Publica `run`, screenshots e `Index`; painel reflete.
8. Workflow sai `0/1/2` conforme RF‑30.

### 6.2 Pull request
`environment=local`, testa build local; **não publica**; o job do gate bloqueia o merge se `reprovado`/`inconclusivo`.

### 6.3 Inconclusivo
Motor não mede (infra). Veredito `inconclusivo` (exit `2`); se for a 2ª seguida do alvo, `reprovado`.

### 6.4 Sob demanda
Manual/local ou um cenário isolado; mesmo contrato; publica só com `publish=true`.

## 7. Casos de borda e erros

| Caso | Comportamento esperado |
|---|---|
| Canvas branco | `AR-01`/`LB-01` falham como `critica`; screenshot anexado. |
| App lenta mas funcional | Espera por condição evita falso positivo; > 60 s → `falhou`. |
| Flaky | 1 retry registrado; persistindo, falha real. |
| `RunReport` inválido | `inconclusivo` com erro de schema; nunca aprova. |
| Allowlist ausente/malformada | Aborta como `inconclusivo`. |
| Origem HTTP pública | Recusada antes do navegador. |
| Pages indisponível | `inconclusivo`; painel mostra defasagem. |
| Seed inválida | Cenário `falhou`; não derruba a suíte. |
| Cenário malformado | Rejeitado no carregamento; execução `inconclusivo`. |
| Execuções concorrentes | Concorrência cancela a anterior; publica a mais nova. |
| Falha ao salvar screenshot | Status não vira `passou` sem a evidência obrigatória. |
| Trace expirado (30 dias) | Painel mostra placeholder "evidência expirada". |

## 8. Critérios de aceite globais (MVP)

- [ ] Apps rodam com **HUD em DOM** e são observáveis só pela UI.
- [ ] Cenários: `AR-01..04`, `LB-01..04`, `SEM-01`, `VIS-01` (10 no total).
- [ ] `RunReport` com `targets[]` válido contra schema em 100% das execuções.
- [ ] Gate reproduz as regras: crítica, 2+ maiores, 1 maior = aviso, menores, 2 inconclusivos, e taxa só com ≥ 20 cenários.
- [ ] Painel com status, filtros, detalhe, screenshots e defasagem.
- [ ] Cadência de 30 min + push/PR/manual, com RN‑07 respeitada.
- [ ] Allowlist bloqueia HTTP público e origem não listada.
- [ ] Custo recorrente zero.
- [ ] Infraestrutura nunca resulta em `aprovado`.

## 9. Rastreabilidade (RF → histórias do PRD)

| RF | Histórias |
|---|---|
| RF-01..09 | 23–30 |
| RF-10..16 | 14–22 |
| RF-17..20 | 10, 22 |
| RF-21..30 | 15–17, 37–39 |
| RF-31..38 | 1–13 |
| RF-39..45 | 31–36 |
| RF-46..51 | 40–46 |

## 10. Fora de escopo

O mesmo de `prd.md` §6 (Fase 2: alertas, SLA/gráficos, onboarding DNS, auth, terceiros, mobile, carga, RUM, pentest). Arquitetura em `design.md`.
