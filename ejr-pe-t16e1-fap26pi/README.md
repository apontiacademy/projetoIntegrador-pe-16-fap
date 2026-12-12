# Brain dump: SimuWatch

## A ideia, sem enfeite

### Robô que testa site como gente testaria

### Problema: site responde 200 OK mas está quebrado por dentro

### Canvas é "caixa fechada": o HTML não mostra o que acontece lá dentro

### Por isso olha pixel e screenshot, não DOM

### Caixa-preta = testa de fora, sem ver o código

## As peças

### 2 simuladores próprios: Arena de Robôs e Labirinto (são as "cobaias")

### Playwright = o navegador robô (clica, digita, tira foto)

### JSON = o resultado de cada teste

### JSON Schema = conferir se o JSON está no formato certo

### Painel = tela bonita com o status e as fotos

### Quality Gate = regra que barra a esteira se algo grave quebrou

### GitHub Actions = o despertador que roda tudo sozinho

### GitHub Pages = onde o painel fica hospedado

## O fluxo (resumo de 1 linha)

### Despertador → robô testa → salva JSON → valida → painel atualiza → gate decide

## Por que é legal / diferenciais

### Custo zero (só GitHub, sem servidor)

### Não precisa do código do site monitorado

### Tem evidência visual (foto), então dá para provar que quebrou

### Criticidade: nem toda falha tem o mesmo peso

## Segurança

### Allowlist: só testa os sites que estão numa lista aprovada

Só HTTPS
Sem token no front-end
Sem dados pessoais

## Fase 2 (futuro)

### Alertas no Slack/Discord/e-mail

Histórico e gráficos de SLA
Assistente para cadastrar novos sites (com prova de domínio por DNS)

## Contexto

### Projeto Integrador da Aponti Academy, em grupo (você está nos créditos pelo @ivan-teotonio)

### Stack: Playwright, TypeScript, JSON Schema, GitHub Actions

### Frase de efeito do projeto: "garantir que cada simulação esteja pronta antes do usuário clicar"

## Dúvidas que ainda ficam abertas

### Quais são exatamente as regras do Quality Gate?

### A cada quanto tempo o coletor roda?

### Quem fez qual parte do projeto?

### O que a banca vai perguntar?
