# Orkestra Bot Architecture

Orkestra OS é propriedade de eklesy.co

Daniel Candido | Sr. Product Manager | AI Strategy

## Sobre

A Orkestra Bot Architecture é uma especificação de barramento agnóstico e governança multi-contexto para motores de inteligência artificial generativa.

Opera **em paralelo ou não** ao Orkestra OS: nunca exclusiva, nunca impeditiva. Pode rodar acoplada ao Orkestra OS ou de forma independente, com as mesmas garantias de isolamento, DLP, HITL, traço e FinOps.

## Documentação

- [Especificação Completa v1.1](docs/orkestra-bot-architecture-v1.1.md)

A especificação inclui:

- Modo acoplado (`coupled`) e modo independente (`standalone`)
- Fonte única da verdade por modo, com isolamento `forbidden_cross_scope: true`
- Envelopes canônicos de entrada e saída em JSON Schema
- FinOps, DLP, HITL, Kill Switch e idempotência
- Golden Dataset de 50 casos, traço observável (`trace_id = run_id`), Tool Registry, memória e prune por uso
- Skill de auditoria `bot-audit` (rascunho v0.1.0-draft, §10): camada de revisão da execução — diagnóstico, proposta de reescrita e testes de validação, sempre com decisão nominal

## Versão

v1.1 — versão vigente deste repositório.

---

Orkestra OS • AI Governance & FinOps at Scale | eklesy.co

## Veja também

- [Orkestra OS v3.3](https://github.com/danielct25/orkestra-os)
- [Kit PM de IA](https://github.com/danielct25/kit-pm-ia) — templates para Product Managers de IA
