# Orkestra Bot Architecture

Orkestra OS é propriedade de eklesy.co

Daniel Candido | Sr. Product Manager | AI Strategy

## Sobre

A Orkestra Bot Architecture é uma especificação de barramento agnóstico e governança multi-contexto para motores de inteligência artificial generativa.

Opera **em paralelo ou não** ao Orkestra OS: nunca exclusiva, nunca impeditiva. Pode rodar acoplada ao Orkestra OS ou de forma independente, com as mesmas garantias de isolamento, DLP, HITL, traço e FinOps.

## Documentação

- [Especificação Completa v1.2-draft](docs/orkestra-bot-architecture-v1.1.md)
- [Changelog](CHANGELOG.md)

A especificação inclui:

- Modo acoplado (`coupled`) e modo independente (`standalone`)
- Fonte única da verdade por modo, com isolamento `forbidden_cross_scope: true`
- Envelopes canônicos de entrada e saída em JSON Schema
- FinOps, DLP, HITL, Kill Switch e idempotência
- Golden Dataset de 50 casos, traço observável (`trace_id = run_id`), Tool Registry, memória e prune por uso
- Skill de auditoria `bot-audit` (rascunho v0.2.0-draft, §10–§11): camada de revisão da execução — diagnóstico, proposta de reescrita e testes de validação adversariais, sempre com decisão nominal
- Perfil abstrato `security-adversarial` com cascata em 2 estágios e comandos de auditoria operacional `/audit-bot`, `/redteam-prompt` e `/triage-sec` (v1.2-draft, §11)
- Binding recomendado Helium/Titanium dos perfis abstratos, envelope de subagente `1.0.0` complementar aos envelopes canônicos e governança do Self-Eval Gate (v1.2-draft, §11.5/C18; contrato no repo do Orkestra OS v3.3.3)

## Versão

v1.2-draft — versão vigente deste repositório (evolução sobre v1.1, 16/dez/2026; adendo C18/§11.5 em 18/dez/2026; hipótese arquitetural [Premissa] até homologação).

---

Orkestra OS • AI Governance & FinOps at Scale | eklesy.co

## Veja também

- [Orkestra OS v3.3.3](https://github.com/danielct25/orkestra-os)
- [Kit PM de IA](https://github.com/danielct25/kit-pm-ia) — templates para Product Managers de IA
