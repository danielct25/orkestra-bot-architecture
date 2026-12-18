# Changelog — Orkestra Bot Architecture

Orkestra OS é propriedade de eklesy.co

Daniel Candido | Sr. Product Manager | AI Strategy

## 2026-12-18 — v1.2-draft, adendo C18 (§11.5)

**O que foi atualizado:**

- Binding recomendado Helium/Titanium dos perfis abstratos no gateway do tenant: `fast-light`/`balanced-workhorse` → Gemini Helium; `security-adversarial`/`deep-reasoning` em `xhigh` → Gemini Titanium, somente com acesso aprovado (acesso restrito a parceiros); sem acesso, `security-adversarial` abstrato com fallback do §11.1 e HITL obrigatório. A abstração agnóstica (C4/D3) não muda.
- Envelope de subagente `1.0.0` como contrato complementar de nível subagente para *fan-out*/*fan-in*, sem substituir os envelopes canônicos de entrada/saída do §4; `trace_id = run_id` mantido. O JSON Schema e o adapter Pydantic v2 vivem no repositório do Orkestra OS (`schemas/subagent-envelope.schema.json`, `adapters/subagent_envelope.py`, pacote em `docs/v3.3.3-patch.md`); aqui fica a governança, sem duplicar o contrato.
- Governança do Self-Eval Gate: *partial retry* (máx. 2 por subagente), *fallback* cruzado entre famílias de modelos e escalonamento para Titanium (com acesso aprovado) e/ou HITL em `PROMPT_INJECTION_DETECTED`, `DLP_SECRET_LEAK`, `SECURITY_RISK_HIGH` e `risk_tier` alto/crítico; `dlp_status.has_secrets=true` ⇒ `blocked` + HITL, sem retry.
- Linha C18 acrescentada ao changelog da especificação; igualação Drive ↔ Git mantida nos três lugares. Skill `bot-audit` (0.2.0-draft) intacta.

**O que não mudou:** hipótese arquitetural [Premissa] até homologação, norma R0, isolamento `forbidden_cross_scope: true`, DLP, HITL, idempotência, `trace_id = run_id` e os demais contratos da v1.1/v1.2-draft.

## 2026-12-16 — v1.1 → v1.2-draft

Atualização a partir da especificação completa (Google Doc) revisada em 16/dez/2026. Rascunho evolutivo [Premissa], mantendo a norma R0 de não-exclusividade e isolamento de falha nos modos `coupled` e `standalone`.

Igualação Drive ↔ Git (16/dez/2026): esta especificação passa a ser a versão canônica única — completa, mesclada e limpa, sem referências internas — publicada com o mesmo conteúdo no GitHub, no Google Doc e no espelho Markdown do Drive.

**O que foi atualizado:**

- Nova seção 11 com o perfil abstrato `security-adversarial` resolvido no gateway do tenant (`bot.gateway.yaml` ou `orkestra.gateway.yaml`), acesso restrito via `allowed_only_for`, fallback determinístico para `deep-reasoning` com registro no traço e roteamento em cascata em 2 estágios: triagem econômica em `fast-light` e análise adversária sob demanda, sob o teto `max_budget_usd` padrão de US$ 0,50/run (alertas em 70% e 90%, bloqueio `FAILED_BUDGET` em 100%).
- Upgrade da skill `bot-audit` de `0.1.0-draft` para `0.2.0-draft` (`skills/bot-audit/SKILL.md`): dimensão 8 ampliada para injeção indireta via MCP e ferramentas externas, geração automatizada de testes adversariais em pares no desenho do AgentDojo, alimentação dos casos gd-021 a gd-050 do Golden Dataset e das evals EV-03 e EV-12. Continua rascunho de homologação; promoção a nó normativo na v3.4 só com medição de valor e aprovação nominal (regra M5).
- Três comandos operacionais de auditoria sob demanda, com o mesmo comportamento nos dois modos: `/audit-bot`, `/redteam-prompt` e `/triage-sec`, com exemplo canônico de configuração de roteamento e DLP.
- Linha C16 acrescentada ao changelog da especificação.
- Referência ao Padrão de HU do Orkestra OS v3.3.2 (§4.15) na seção 11.4, linha C17, sem duplicar o template; igualação Drive ↔ Git mantida nos três lugares.

**O que não mudou:** hipótese arquitetural [Premissa] até homologação, norma R0, isolamento `forbidden_cross_scope: true`, DLP, HITL, idempotência, `trace_id = run_id` e os demais contratos da v1.1.

## 2026-12-08 — v1.1 com skill bot-audit em rascunho

Seção 10 com a skill `bot-audit` `0.1.0-draft`: dez dimensões de auditoria, fluxo em 5 etapas com gate do decisor nominal e revisão do estado da arte.

## 2026-12-04 — Publicação inicial

Especificação Completa v1.1, LICENSE MIT e links cruzados para Orkestra OS e Kit PM de IA.
