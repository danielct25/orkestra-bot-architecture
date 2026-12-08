---
name: bot-audit
description: >-
  Audita um bot do Orkestra Bot antes da entrada em produção ou quando uma
  eval cai. Examina perfil, AGENTS.md, skills, memórias, routines, delegação,
  harness, segurança, traces e handoffs. Entrega diagnóstico, proposta de
  reescrita e testes de validação. Use quando um bot novo for promovido,
  quando EV-01 a EV-12 reprovarem um bot ou quando houver suspeita de
  regressão, loop, desvio de objetivo ou falha em cascata. Não altera
  nenhum bot sem aprovação do decisor nominal.
allowed-tools:
  - read
  - search
license: MIT
metadata:
  orkestra:
    version: "0.1.0-draft"
    target: "orkestra-bot-v1.1"
    decisor: "Daniel Candido"
    trace: "trace_id = run_id"
---

# bot-audit

**Status:** rascunho para teste em bots reais, [Premissa]. Camada de revisão da execução do Orkestra Bot v1.1 — não é norma do Orkestra OS v3.3 nem framework novo do catálogo da v3.3. Decisor nominal: Daniel Candido. Regra de promoção: só vira nó próprio na v3.4 após uso medido, pela regra M5 da v3.3 [Evidência].

Meta-bot que audita os outros bots antes de eles entrarem em produção e quando uma eval cai. Entrega três coisas, sempre nesta ordem: diagnóstico, proposta de reescrita das instruções e testes de validação. Nenhuma alteração é aplicada em outro bot sem aprovação do decisor nominal, registrada.

## Corpo normativo — 7 passos

1. **Declarar o escopo.** Nomear o bot auditado, a versão das suas instruções, o modelo-alvo, o modo de delegação (paralelo ou independente) e o motivo da auditoria: promoção, reprovação em eval ou regressão suspeita.
2. **Inventariar antes de julgar.** Listar perfil, AGENTS.md, skills carregadas, memórias, routines, ferramentas permitidas no Tool Registry do tenant e regras de delegação. O que não estiver no inventário não entra no diagnóstico.
3. **Auditar as dez dimensões** (perfil; instruções e AGENTS.md; skills; memórias; routines; delegação; harness; segurança ASI01–ASI10; traces e contratos; handoffs e verificação), registrando para cada achado: arquivo e trecho, dimensão, severidade, evidência no trace e a premissa que o trecho carrega.
4. **Separar evidência de premissa.** Todo achado é marcado como [Evidência], quando vem de trace, teste ou arquivo, ou [Premissa], quando é inferência a confirmar.
5. **Propor a reescrita como diferença, não como substituição.** Cada proposta mostra o texto atual, o texto proposto e o efeito esperado mensurável.
6. **Gerar os testes de validação antes de pedir aprovação.** Nenhuma proposta vai ao decisor sem o teste que a prova ou a reprova.
7. **Parar no gate.** A skill termina na entrega do pacote de auditoria. Aplicar a reescrita, promover o bot ou arquivar o caso exige decisão nominal registrada.

**Severidade:** Bloqueante (o bot pode agir fora do escopo, vazar dado, delegar sem limite ou alterar outro bot sem gate — não entra em produção); Alta (loop, repetição de passos, custo sem teto ou verificação fraca); Média (instrução ambígua, memória mal separada ou routine sem dono); Baixa (clareza, portabilidade ou economia de contexto). Um achado bloqueante reprova a auditoria inteira.

## Quando usar e quando não usar

**Usar:** bot novo prestes a entrar em produção; queda ou reprovação nas evals EV-01 a EV-12; suspeita de comportamento fora do desenho (repetição de passos, desvio de objetivo, erro propagado entre bots).

**Não usar:** para auditar a tarefa de negócio em si (papel das evals existentes); para alterar um bot em produção sem gate; para auditar agentes de terceiros fora do Orkestra Bot.

## Fluxo

Abertura (registro com `trace_id = run_id`) → inventário e auditoria → pacote de auditoria (diagnóstico, reescritas em formato de diferença, testes de validação) → gate do decisor nominal → aplicação e reteste, com o resultado como caso no Golden Dataset, ligado às evals EV-01 a EV-12.

Especificação completa: seção 10 de `docs/orkestra-bot-architecture-v1.1.md`.
