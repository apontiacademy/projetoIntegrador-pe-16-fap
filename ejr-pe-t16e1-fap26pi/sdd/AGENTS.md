# AGENTS.md — SimuWatch

Guia para qualquer agente de IA (ou pessoa) que for trabalhar neste projeto. Leia antes de propor mudanças.

## 1. Estado atual: SOMENTE DOCUMENTAÇÃO

- **Nada de código nesta fase.** Não criar `package.json`, não instalar dependências, não scaffoldar apps, não escrever implementação.
- O objetivo agora é deixar o projeto **pronto para implementar**: `prd.md`, `spec.md`, `design.md`, `plan.md`, `tasks.md` e este guia.
- A implementação só começa quando a equipe aprovar o `design.md` **e** decidir executar o `plan.md` (skill `executing-plans` ou `subagent-driven-development`).
- Branch atual do trabalho: `docs/prd-simuwatch`.

## 2. Mapa dos documentos (ordem de leitura)

| Documento | Para que serve |
|---|---|
| [`prd.md`](./prd.md) | Problema, solução, 46 histórias de usuário, escopo e fora de escopo. |
| [`spec.md`](./spec.md) | Comportamento testável: RF/RNF/RN, contratos, fluxos, casos de borda, aceite. |
| [`design.md`](./design.md) | Arquitetura, módulos/interfaces, ADRs, CI/CD, segurança, riscos. |
| [`plan.md`](./plan.md) | Plano TDD tarefa a tarefa (o **como**), com passos e comandos. |
| [`tasks.md`](./tasks.md) | Backlog acionável por épico, com dependências e aceite. |
| `AGENTS.md` | Este guia: regras, convenções, comandos. |

**Regra de ouro:** se código e documentação divergirem, **pare** e decida conscientemente qual está certo; atualize o outro. Não “conserte” o código para bater com um doc desatualizado sem registrar a decisão.

> **Localização:** este guia e os demais documentos vivem em `sdd/`. Os caminhos de código (`apps/`, `packages/`, `scenarios/`, `config/`, `baselines/`, `.github/`) são relativos à raiz do projeto, **um nível acima de `sdd/`**.
>
> **Descoberta automática:** agentes normalmente procuram `AGENTS.md` na raiz. Se este arquivo não for carregado automaticamente, registre-o nas instruções do OpenCode (ex.: `"instructions": ["sdd/AGENTS.md"]`) ou mantenha um `AGENTS.md` mínimo na raiz apontando para cá.

## 3. O produto em um parágrafo

SimuWatch faz **observabilidade sintética caixa‑preta** de duas aplicações web em `<canvas>` (Arena de Robôs e Labirinto). Um motor Playwright usa as apps como um humano, valida renderização/controles, captura evidências, gera um `RunReport` JSON validado por schema, e um **Quality Gate por severidade** decide se a esteira passa, avisa ou é barrada. Painel estático no GitHub Pages; custo zero.

## 4. Arquitetura alvo

```
apps/arena-robos, apps/labirinto, apps/dashboard   ← Vite + TS + Canvas 2D + HUD em DOM
packages/core                                       ← domínio puro: contratos, schema, gate, allowlist
packages/collector                                  ← runner Playwright + evidências
packages/cli                                        ← collect, publish, build-allowlist
scenarios/, config/, baselines/                     ← dados versionados
.github/workflows/simuwatch-*.yml                   ← CI/CD na raiz do repositório
```

- `core` **não** importa Playwright nem DOM.
- `collector` importa `core`.
- `apps/*` não importam o monitoramento.
- `dashboard` lê apenas JSON publicado.

Detalhes e interfaces: `design.md` §5–§6.

## 5. Invariantes (não viole)

1. **Caixa‑preta:** nada de `window.__test`, hooks ou API de teste nas apps. Observação só por **canvas + HUD em DOM** visível.
2. **Allowlist:** produção **somente HTTPS**; `http://localhost`/`127.0.0.1` só em `environment=local`. Recusar antes de abrir o navegador.
3. **Determinismo:** `?seed=` e `?deterministic=1`; viewport fixo; `prefers-reduced-motion`.
4. **Sem `sleep` fixo:** espere por condição observável.
5. **Contrato:** todo `RunReport`/`Policy`/`Scenario`/`Allowlist` passa por JSON Schema (Ajv) antes de uso.
6. **Histórico imutável:** `runId` nunca é sobrescrito; correção gera nova execução.
7. **Gate:** `blockOnCritical=true`, `maxMajorFailures=1`, `minApprovedRate=0.95`, `minScenariosForRate=20`, `maxConsecutiveInconclusive=2`. Exit `0/1/2`.
8. **Falha de infra nunca aprova:** `inconclusivo` não é `aprovado`.
9. **Retenção:** screenshots 7 dias; traces 30 dias; JSON permanente; índice com 30 execuções.
10. **Privacidade:** nenhum dado pessoal; entradas de teste fictícias; nenhum segredo em asset público.

## 6. Comandos (serão criados na implementação)

> Ainda **não existem** — aparecem nas Tasks 1, 10–12 e 15. Não tente rodá‑los agora.

```bash
npm install                 # T-01
npm run build               # T-01/T-07/T-08/T-13
npm test                    # Vitest (unit/contrato)
npm run test:e2e            # Playwright (T-09)
npx simuwatch collect       --scenarios scenarios --base-url <url> --env <local|producao> --out dist --trigger manual
npx simuwatch build-allowlist --from allowlist.src.json --out config/allowlist.json
npx simuwatch publish       --run dist/run.json --pages <checkout-gh-pages>
```

## 7. Convenções

- **TypeScript estrito**; Node 22 LTS; npm workspaces.
- Identificadores de código em **inglês**; textos de interface em **pt‑BR**.
- Arquivos pequenos e focados; um responsável por arquivo.
- Testes antes da implementação (TDD); testar **comportamento externo**, não detalhe interno.
- Commits pequenos: `feat(scope): …`, `fix(scope): …`, `docs: …`, `ci: …`, `chore: …`.
- Workflows **na raiz** `.github/workflows/` com prefixo `simuwatch-` e `paths` de `ejr-pe-t16e1-fap26pi/**`.

## 8. Segurança e limites do repositório

- **Não altere** as pastas das outras equipes (`ejr-pe-t16e2/3/4`).
- **Não** faça push direto em `Main` sem revisão; trabalhe em branch.
- Publicações no `gh-pages` usam `concurrency: gh-pages-write` (global) e gravam **somente** em `/ejr-pe-t16e1-fap26pi/`.
- Nunca comite tokens, `.env` ou credenciais.
- Em PR de fork, não publicar.

## 9. Como estender

- **Novo cenário:** adicionar JSON em `scenarios/` (validado por `ScenarioDefinition`). Não alterar o motor.
- **Nova app monitorada:** adicionar entrada na allowlist + cenários + (se necessário) adaptador fino de seletores no coletor.
- **Mudar rigor do gate:** editar `config/policy.json` (validado por `Policy`), nunca hardcode.
- **Nova métrica visual:** atualizar baseline e limiar documentado em `spec.md`/`design.md`.

## 10. Fluxo de trabalho (Superpowers)

1. Trabalho novo → skill `brainstorming`.
2. Design aprovado → `writing-plans`.
3. Execução → `executing-plans` (nativo) ou `subagent-driven-development`.
4. Código → `test-driven-development`.
5. Antes de dizer “pronto” → `verification-before-completion`.
6. Fechar branch → `finishing-a-development-branch`.

IDs das skills no OpenCode são curtos (sem `superpowers:`).

## 11. Equipe e créditos

Projeto Integrador · Aponti Academy · Equipe 1 (`t16e1`).
Créditos do deck: `@laas26`, `@ivan-teotonio`, `@MdSFelpe`, `@iKazuh`.

> Atribuição de módulos por pessoa ainda pendente (ver `prd.md` §7). Preencher antes da entrega.
