# PRD — SimuWatch

**Observabilidade Sintética e Quality Gate para Aplicações Web Interativas**

- **Projeto Integrador · Aponti Academy** — Equipe 1 (`t16e1`)
- **Fontes:** brain dump do projeto (conteúdo em `README.md`) + deck _SimuWatch_ (5 páginas)
- **Stack:** Playwright · TypeScript · JSON Schema · GitHub Actions · GitHub Pages
- **Status:** rascunho para revisão da equipe
- **Documento:** PRD único (produto + módulos), conforme decisão da equipe

> ⚠️ Observação de origem: o arquivo `braim-dump.md` está vazio (0 bytes). O conteúdo do brain dump encontra-se no `README.md`. Este PRD consolida as duas fontes.

---

## 1. Problem Statement

Quem mantém uma **aplicação web interativa baseada em `<canvas>`** enfrenta um ponto cego: a página pode responder **HTTP 200 OK** e ainda assim estar **quebrada por dentro** — o canvas não renderiza, os controles não respondem, o estado/score não atualiza ou a experiência trava. Como o HTML não expõe o que acontece dentro do canvas, o monitoramento tradicional (status code, uptime, tamanho de resposta) **não vê essas falhas**.

Consequências para quem opera o produto:

- **O usuário descobre o defeito antes da equipe** — não há sinal automático de degradação da experiência.
- **Não há prova visual** — quando a falha é relatada, não existe evidência objetiva (imagem/registro) para reproduzir e corrigir.
- **Toda falha pesa igual** — sem classificação de criticidade, ou se bloqueia a esteira por qualquer detalhe, ou se libera mesmo com algo grave quebrado.
- **Ferramentas comerciais de observabilidade sintética custam caro** e exigem servidor, o que é inviável para um projeto acadêmico de custo zero.
- **Não há histórico confiável** para acompanhar se o produto está melhorando ou piorando ao longo do tempo.

O problema, na voz do usuário: _"meu site responde 200, o painel de uptime fica verde, mas quando eu abro, a tela está em branco e eu só descubro isso pelo reclamação do cliente."_

## 2. Solution

O **SimuWatch** é uma plataforma **serverless** de **observabilidade sintética caixa‑preta**: um robô (Playwright) abre aplicações web interativas e as usa **como uma pessoa usaria** — clica, digita, espera, observa —, valida que a **renderização gráfica e os controles funcionam** e registra **evidências visuais** de cada execução.

A plataforma monitora **duas aplicações próprias em `<canvas>`**, usadas como "cobaias" de validação de ponta a ponta:

1. **Arena de Robôs** — simulação 2D em canvas.
2. **Labirinto** — navegação 2D em canvas.

Cada execução gera um **resultado estruturado em JSON**, validado por **JSON Schema**. Um **painel estático** publicado no GitHub Pages exibe o status, o histórico e as fotos. Um **Quality Gate** aplica uma política **por severidade** e decide se a esteira de CI/CD **passa ou é barrada**. Tudo roda de graça em **GitHub Actions + Pages**, sem servidor fixo.

### 2.1 Como funciona (fluxo)

```
Despertador (GitHub Actions)
   → robô (Playwright) testa as apps como um humano
   → salva resultado em JSON
   → valida contra JSON Schema
   → publica evidências + atualiza o painel
   → Quality Gate decide (passa / avisa / barra)
```

### 2.2 Diferenciais

- **Custo zero recorrente** — infraestrutura serverless (GitHub Actions + Pages), sem servidor.
- **Agnóstico / caixa‑preta** — monitora de fora, **sem precisar do código‑fonte** da aplicação monitorada.
- **Evidência visual** — screenshot (e trace/console na falha) provam que quebrou.
- **Criticidade** — nem toda falha tem o mesmo peso; o gate distingue o que barra do que só reporta.
- **Seguro por desenho** — allowlist estrita (somente HTTPS), nenhum token no front‑end, nenhum dado pessoal.
- **Extensível** — cenários são **declarativos**; adicionar cobertura não exige reescrever o motor.

### 2.3 Métricas de sucesso (MVP)

| Métrica | Meta |
|---|---|
| Cobertura dos fluxos essenciais das 2 apps | 100% dos cenários essenciais definidos |
| Tempo da suíte completa | < 5 min por execução |
| Custo recorrente de infraestrutura | R$ 0 / US$ 0 |
| Painel atualizado após a execução | < 5 min |
| Flakiness (resultado instável sem mudança real) | < 2% dos cenários |
| Falsos negativos críticos (falha real passando) | 0 em revisão da banca |
| Falsos positivos (falha reportada sem defeito) | < 5%, com ajuste de limiar documentado |

## 3. User Stories

### Operação e observação (painel)

1. Como **operador do produto**, quero ver o **status atual** de cada aplicação monitorada, para saber em segundos se a experiência está saudável.
2. Como **operador**, quero ver **quando foi a última execução** e há quanto tempo, para detectar quando o monitoramento parou de rodar.
3. Como **operador**, quero ver o **veredito do Quality Gate** e os **motivos**, para entender por que a esteira passou ou foi barrada.
4. Como **operador**, quero **filtrar por aplicação**, para focar na que me interessa.
5. Como **operador**, quero **filtrar por severidade** (crítica/maior/menor), para priorizar o que é grave.
6. Como **operador**, quero **filtrar por período**, para investigar uma janela de tempo específica.
7. Como **operador**, quero abrir o **detalhe de um cenário** com os passos executados, para entender onde falhou.
8. Como **operador**, quero ver o **screenshot de evidência** de sucesso e de falha, para confirmar com os próprios olhos.
9. Como **operador**, quero acessar **trace/console** da execução que falhou, para diagnosticar a causa.
10. Como **operador**, quero um **histórico imutável** (execuções passadas não mudam), para confiar nos registros.
11. Como **operador**, quero um **indicador de "sem dados recentes"**, para não confundir ausência de execução com saúde.
12. Como **operador**, quero que o painel **funcione no celular**, para checar o status fora do desktop.
13. Como **operador**, quero que o painel **funcione sem backend e sem login**, para manter custo zero e simplicidade.

### Cenários e qualidade

14. Como **engenheiro de QA**, quero **adicionar um cenário declarativamente** (sem escrever código novo do motor), para escalar a cobertura com segurança.
15. Como **engenheiro de QA**, quero **definir a severidade de cada cenário**, para que o gate trate cada falha conforme o peso.
16. Como **engenheiro de QA**, quero **configurar os limiares** da política do gate, para calibrar o rigor da esteira.
17. Como **engenheiro de QA**, quero ver a **taxa de sucesso por aplicação**, para acompanhar a qualidade ao longo do tempo.
18. Como **engenheiro de QA**, quero **distinguir falha real de instabilidade**, para não perseguir falso defeito.
19. Como **engenheiro de QA**, quero receber **comparação visual** quando houver regressão, para avaliar o impacto.
20. Como **engenheiro de QA**, quero **rodar um cenário isolado sob demanda**, para investigar rapidamente.
21. Como **engenheiro de QA**, quero **rodar a suíte inteira sob demanda**, para validar antes de um release.
22. Como **engenheiro de QA**, quero ser **avisado quando o JSON de resultado violar o schema**, para não publicar dado inválido.

### Desenvolvimento das aplicações monitoradas

23. Como **desenvolvedor da Arena de Robôs**, quero um cenário que valide a **renderização do canvas**, para garantir que a tela nunca fica em branco.
24. Como **desenvolvedor da Arena de Robôs**, quero um cenário que valide os **controles de teclado**, para garantir que o robô responde ao input.
25. Como **desenvolvedor da Arena de Robôs**, quero um cenário que valide a **atualização de estado/score**, para garantir que a lógica interna progride.
26. Como **desenvolvedor do Labirinto**, quero um cenário que valide a **movimentação**, para garantir que a navegação funciona.
27. Como **desenvolvedor do Labirinto**, quero um cenário que valide **colisão e objetivo**, para garantir as regras do jogo.
28. Como **desenvolvedor**, quero um **modo determinístico por seed**, para que os testes sejam reproduzíveis.
29. Como **desenvolvedor**, quero **evidência visual da falha**, para provar o defeito sem depender de relato.
30. Como **desenvolvedor**, quero que o monitoramento **não exija instrumentar o código** da aplicação, para não acoplar produto e teste.

### Segurança e governança

31. Como **administrador da plataforma**, quero manter uma **allowlist de origens HTTPS**, para que o robô só teste alvos aprovados.
32. Como **administrador**, quero um **gerador visual de allowlist**, para configurar alvos com menos erro.
33. Como **administrador**, quero que o motor **recuse qualquer origem fora da allowlist ou sem HTTPS**, para evitar uso indevido.
34. Como **administrador**, quero garantir que **nenhum segredo/token fique no front‑end**, para não vazar credenciais.
35. Como **administrador**, quero garantir que **nenhum dado pessoal seja coletado**, para cumprir privacidade desde o início.
36. Como **responsável**, quero **auditar quando e o que rodou**, para rastrear a operação.

### Esteira e automação (CI/CD)

37. Como **responsável pelo pipeline**, quero receber um **veredito binário** (passa/falha) e código de saída, para integrar o gate à esteira.
38. Como **responsável pelo pipeline**, quero **barrar merge/deploy em falha crítica**, para impedir regressão grave.
39. Como **responsável pelo pipeline**, quero **seguir mesmo com uma falha maior isolada**, para não bloquear por ruído.
40. Como **responsável pelo pipeline**, quero **execução agendada a cada 30 minutos**, para detectar degradação rapidamente.
41. Como **responsável pelo pipeline**, quero **execução em push e pull request**, para validar mudanças antes do merge.
42. Como **responsável pelo pipeline**, quero **evitar execuções concorrentes sobrepostas**, para não disputar recursos nem duplicar publicação.
43. Como **responsável pelo pipeline**, quero **timeouts por cenário e por execução**, para que um travamento não segure a esteira.
44. Como **responsável pelo pipeline**, quero que **falha do próprio coletor** seja tratada como **inconclusiva com alerta**, para nunca passar "verde falso".
45. Como **responsável pelo pipeline**, quero **artefatos com retenção definida**, para controlar custo e armazenamento.
46. Como **responsável pelo projeto**, quero **operar sem servidor e sem custo fixo**, para manter o projeto sustentável.

## 4. Implementation Decisions

### 4.1 Módulos

**Aplicações-cobaia**

- **Simulador Arena de Robôs** — aplicação 2D em `<canvas>`; fluxo essencial: render inicial, movimentação por teclado, coleta/score, colisão. Expõe estado **apenas pela interface** (o teste não acessa API interna), com **seed por parâmetro de URL** para determinismo.
- **Simulador Labirinto** — aplicação 2D em `<canvas>`; fluxo essencial: render, navegação, paredes/colisão, chegada ao objetivo. Mesmo contrato de determinismo e de observação externa.

**Plataforma**

- **Motor de Coleta (Playwright)** — executa **definições de cenário declarativas** (alvo, passos, asserções, severidade, evidências). É o núcleo genérico: novo cenário = nova definição; adaptadores finos por app cuidam só de seletores/teclas. Responsável por capturar screenshot, console e trace.
- **Modelo de Resultado (RunReport)** — estrutura canônica por execução (ver 4.2). Fonte única de verdade para gate, painel e histórico.
- **Validador de Contrato (JSON Schema)** — valida `RunReport` e a configuração/allowlist; entrada inválida vira **inconclusivo**, nunca "aprovado".
- **Quality Gate** — módulo **puro** `avaliar(RunReport, Política) → Veredito`. Sem I/O, testável em isolamento; concentra toda a regra de decisão.
- **Publicador de Evidências** — grava a execução de forma **imutável**, atualiza o índice agregado e associa imagens/traces.
- **Painel Estático** — consome índice e execuções publicadas; filtros, detalhe, veredito e indicador de defasagem. Sem backend e sem login.
- **Allowlist & Configuração** — origens HTTPS aprovadas, cenários por alvo, severidade e limiares; inclui **gerador visual** de allowlist e validação por schema.
- **Orquestração (GitHub Actions)** — agenda, gatilhos, concorrência, timeouts, upload de artefatos e publicação no Pages.

### 4.2 Contratos de dados (conceituais, sem código)

**RunReport** (por execução):

- identidade: `runId`, `timestamp`, `origem` (agendada/push/PR/manual);
- alvos: lista de aplicação/URL/ambiente com seus resultados;
- cenário: identificador, descrição, **severidade**;
- resultado: `status` (`passou` | `falhou` | `erro` | `inconclusivo`), duração, passos executados, motivo da falha;
- técnico: erros de console, requisições falhas observáveis, `seed`, viewport;
- evidências: referências a screenshots/trace (sucesso e falha);
- contexto: commit/versão, identificador da execução no CI.

**Política do Gate**:

- limiares por severidade (crítica/maior/menor);
- taxa mínima de cenários aprovados;
- limite de falhas maiores toleradas;
- regra de escalonamento de inconclusivos.

**Veredito**:

- `aprovado` | `aprovado_com_aviso` | `reprovado`;
- lista de motivos legíveis;
- lista de achados bloqueantes.

### 4.3 Taxonomia de severidade

| Severidade | Definição | Exemplo |
|---|---|---|
| **Crítica** | Impede o uso da aplicação. | Canvas em branco, app não carrega, erro fatal que trava a interação. |
| **Maior** | Funcionalidade central degradada. | Controle essencial sem resposta, score/estado não atualiza, divergência visual acima do limiar. |
| **Menor** | Qualidade/cosmético, sem impedir uso. | Variação visual pequena, desalinhamento, lentidão dentro do aceitável. |

### 4.4 Política do Quality Gate (padrão do MVP, configurável)

- **Reprova** (barra a esteira) quando ocorrer **qualquer** das condições:
  - ≥ 1 falha **crítica**; **ou**
  - ≥ 2 falhas **maiores** na mesma execução; **ou**
  - taxa de cenários aprovados **< 95%** — regra avaliada apenas quando a execução tiver **≥ 20 cenários**; no MVP (10 cenários), valem só as regras de severidade (senão 1 falha já daria 90% e o "1 maior = aviso" nunca ocorreria).
- **Aprova com aviso** quando houver **exatamente 1 falha maior** (não bloqueia, mas aparece destacado).
- **Aprova** quando só houver falhas **menores** ou nenhuma.
- **Falha menor nunca bloqueia**; vira item de backlog visível no painel.
- **Proteção contra gate cego:** se o próprio coletor falhar (infraestrutura), a execução é **inconclusiva** e **não** aprova; **2 inconclusivos seguidos** escalam para **reprovado** até investigação.

### 4.5 Cadência e execução

- **Agendada:** a cada **30 minutos** (cron do GitHub Actions).
- **Gatilhos adicionais:** `push`, `pull request` e execução **manual**.
- **Sob demanda:** execução de **um cenário isolado** para investigação.
- **Concorrência:** grupo de concorrência por ambiente para **não sobrepor** execuções; a mais nova substitui a pendente.
- **Timeouts:** por cenário (padrão **60 s**) e por execução (padrão **10 min**).
- **Retry:** no máximo **1 tentativa** extra em falha não crítica, sempre **registrada** no relatório (retry não mascara instabilidade).

### 4.6 Determinismo e evidências

- **Seed explícita** nos simuladores para resultados reproduzíveis.
- **Viewport fixo** e **animação reduzida** durante a coleta.
- **Espera por condição** (elemento/estado), nunca `sleep` fixo.
- **Evidência:** screenshot sempre; em falha, também trace e console.
- **Retenção:** artefatos pesados por **30 dias**; **resumo JSON e índice permanecem** como histórico imutável.

### 4.7 Segurança

- **Allowlist estrita** e **somente HTTPS**; o motor recusa qualquer origem fora da lista.
- **Nenhum token/segredo no front‑end**; credenciais, se existirem, ficam em secrets do CI.
- **Nenhum dado pessoal** coletado (uso de dados fictícios nos simuladores).
- **Sem acesso ao código‑fonte** do alvo — o teste é caixa‑preta.
- **Menor privilégio** nos workflows (permissões mínimas) e escopo restrito de publicação.

### 4.8 Stack

- **Linguagem:** TypeScript.
- **Automação de navegador:** Playwright.
- **Contrato:** JSON Schema (validação no CI).
- **CI/CD e hospedagem:** GitHub Actions + GitHub Pages.
- **Testes:** runner de testes unitários (Vitest) + Playwright para E2E.
- **Painel:** site estático sem backend.

## 5. Testing Decisions

**Princípio:** testar **comportamento externo**, nunca detalhes de implementação. Um bom teste descreve o que o usuário/operador observa (canvas renderizou, controle respondeu, gate decidiu X), não como o código está organizado.

**Módulos testados e tipo de teste:**

- **Quality Gate** — testes unitários **orientados a tabela** cobrindo cada regra (crítica, 1 maior, 2+ maiores, taxa < 95%, menores, inconclusivos e escalonamento). Módulo puro, sem I/O.
- **Validador de Contrato** — testes unitários com JSON válido, inválido e limítrofe; inválido ⇒ inconclusivo.
- **Allowlist & Configuração** — testes unitários: HTTPS obrigatório, origem fora da lista recusada, schema da configuração.
- **Motor de Coleta** — testes **E2E** contra os dois simuladores com seed fixa; inclui cenário de falha **injetada** para provar captura de evidência e reprovação do gate.
- **Painel** — testes de contrato do índice/execuções (schema) e verificação de que estados (saudável, degradado, reprovado, defasado) são renderizados.
- **Orquestração** — teste de fumaça do workflow: veredito binário, código de saída, timeout e concorrência.

**Prior art:** o repositório é _greenfield_ (ainda não há código). Este PRD estabelece as convenções: **Playwright** para E2E, **Vitest** para unitários, **fixtures = os próprios simuladores**, **golden JSON** para contratos. Os testes unitários do gate e do validador devem ser escritos **antes** da implementação (TDD).

**Fora do escopo de teste:** pixel‑perfect do painel, passos internos do Playwright, e desempenho de carga das aplicações monitoradas.

## 6. Out of Scope

- **Fase 2 — alertas proativos:** webhooks Slack/Discord, notificação por e‑mail e deduplicação de incidentes.
- **Fase 2 — histórico temporal:** gráficos de SLA semanal, tendências de latência e painéis analíticos.
- **Fase 2 — onboarding:** assistente de allowlist com **prova de domínio por DNS** e configuração guiada.
- **Autenticação/multiusuário** no painel (permanece estático e público).
- **Monitoramento de sites de terceiros** além dos alvos de demonstração da allowlist.
- **Aplicações fora de `<canvas>`**, apps mobile e testes de carga/performance.
- **RUM (monitoramento real de usuário)** e qualquer coleta de dados pessoais.
- **Pentest/auditoria de segurança formal** (há segurança por desenho, não certificação).

## 7. Further Notes

### Equipe e contexto

- **Origem:** Projeto Integrador da Aponti Academy, em grupo. Créditos do deck: `@laas26`, `@ivan-teotonio`, `@MdSFelpe`, `@iKazuh`.
- **Frase de efeito:** _"Garantindo que cada simulação esteja realmente pronta antes do usuário clicar."_
- **Divisão de trabalho por módulo:** ainda **não definida** neste documento — preencher antes da entrega (o brain dump já apontava essa lacuna).

### Itens abertos (do brain dump) e como este PRD resolve

- **Regras do Quality Gate** → definidas em 4.4 (por severidade, com proteção contra gate cego).
- **Cadência do coletor** → 4.5 (cron de 30 min + push/PR/manual).
- **Quem fez o quê** → pendente; sugestão de tabela de responsáveis por módulo.
- **O que a banca vai perguntar** → ver abaixo.

### Perguntas prováveis da banca (preparação)

1. Como vocês provam que o monitoramento é **caixa‑preta** de verdade?
2. Como evitam **falsos positivos** (ex.: canvas legitimamente lento)?
3. O que acontece se o **coletor** quebrar — o gate fica "verde falso"?
4. Como a **allowlist** impede uso indevido da plataforma?
5. Qual o **custo real** e como ele se mantém zero em escala?
6. Como um **novo site/cenário** entra sem reescrever o motor?

### Próximos passos

1. Revisar e aprovar este PRD com a equipe.
2. Transformar em **plano de implementação** (fases, fatias verticais, critérios de aceite).
3. Implementar com **TDD**, começando pelo Quality Gate e pelo validador (módulos puros).
4. Consolidar o brain dump em `braim-dump.md` (hoje vazio) ou remover o arquivo para evitar duplicidade com o `README.md`.

### Glossário

- **Observabilidade sintética:** teste automatizado que simula um usuário real.
- **Caixa‑preta:** testa de fora, sem ver/alterar o código da aplicação.
- **Quality Gate:** regra que decide se a esteira passa, avisa ou é barrada.
- **Evidência:** screenshot/trace/console que comprova o resultado.
- **Inconclusivo:** a execução não pôde medir o alvo (falha do próprio coletor); não é aprovação.
