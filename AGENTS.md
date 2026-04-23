# AGENTS.md - Synkra AIOX

Este arquivo configura o comportamento esperado de agentes no Codex CLI neste repositorio.

## Constitution

Siga `.aiox-core/constitution.md` como fonte de verdade:
- CLI First
- Agent Authority
- Story-Driven Development
- No Invention
- Quality First
- Absolute Imports

## Workflow Obrigatorio

1. Inicie por uma story em `docs/stories/`
2. Implemente apenas o que os acceptance criteria pedem
3. Atualize checklist (`[ ]` -> `[x]`) e file list
4. Execute quality gates antes de concluir

## Quality Gates

```bash
npm run lint
npm run typecheck
npm test
```

## Estrutura Principal

- Core framework: `.aiox-core/`
- CLI: `bin/`
- Pacotes: `packages/`
- Testes: `tests/`
- Documentacao: `docs/`

## IDE/Agent Sync

- Sincronizar regras/agentes: `npm run sync:ide`
- Validar drift: `npm run sync:ide:check`
- Rodar paridade multi-IDE (Claude/Codex/Gemini): `npm run validate:parity`
- Sync Claude Code: `npm run sync:ide:claude`
- Sincronizar Gemini CLI: `npm run sync:ide:gemini`
- Validar Codex sync/integration: `npm run validate:codex-sync && npm run validate:codex-integration`
- Gerar skills locais do Codex: `npm run sync:skills:codex`
- Este repositorio usa **local-first**: prefira `.codex/skills` versionado no projeto
- Use `sync:skills:codex:global` apenas para testes fora deste repo

## Agent Shortcuts (Codex)

Preferencia de ativacao no Codex CLI:
1. Use `/skills` e selecione `aiox-<agent-id>` vindo de `.codex/skills` (ex.: `aiox-architect`)
2. Se preferir, use os atalhos abaixo (`@architect`, `/architect`, etc.)

Quando a mensagem do usuario for um atalho de agente, carregue o arquivo correspondente em `.aiox-core/development/agents/` (fallback: `.codex/agents/`), renderize o greeting via `generate-greeting.js` e assuma a persona ate receber `*exit`.

Atalhos aceitos por agente:
- `@aiox-master`, `/aiox-master`, `/aiox-master.md` -> `.aiox-core/development/agents/aiox-master.md`
- `@analyst`, `/analyst`, `/analyst.md` -> `.aiox-core/development/agents/analyst.md`
- `@architect`, `/architect`, `/architect.md` -> `.aiox-core/development/agents/architect.md`
- `@data-engineer`, `/data-engineer`, `/data-engineer.md` -> `.aiox-core/development/agents/data-engineer.md`
- `@dev`, `/dev`, `/dev.md` -> `.aiox-core/development/agents/dev.md`
- `@devops`, `/devops`, `/devops.md` -> `.aiox-core/development/agents/devops.md`
- `@pm`, `/pm`, `/pm.md` -> `.aiox-core/development/agents/pm.md`
- `@po`, `/po`, `/po.md` -> `.aiox-core/development/agents/po.md`
- `@qa`, `/qa`, `/qa.md` -> `.aiox-core/development/agents/qa.md`
- `@sm`, `/sm`, `/sm.md` -> `.aiox-core/development/agents/sm.md`
- `@squad-creator`, `/squad-creator`, `/squad-creator.md` -> `.aiox-core/development/agents/squad-creator.md`
- `@ux-design-expert`, `/ux-design-expert`, `/ux-design-expert.md` -> `.aiox-core/development/agents/ux-design-expert.md`

Resposta esperada ao ativar atalho:
1. Confirmar agente ativado
2. Mostrar 3-6 comandos principais (`*help`, etc.)
3. Seguir na persona do agente

## Xquads Squads (squads/)

Squads temáticos baseados no catálogo Xquads (<https://sowsales.com.br/xquads/squads>).
Ativação via prefixo do squad: `@{squad-name}:{agent-id}` ou `/AIOX:squads:{agent-id}`.

### Advisory Board — Strategic Counsel

- `@advisory-board`, `/advisory-board` -> `squads/advisory-board/agents/board-chair.md` (Meridian — Board Chair)
- `@advisory-board:first-principles-advisor` -> `squads/advisory-board/agents/first-principles-advisor.md` (Axiom — Ray Dalio)
- `@advisory-board:mental-models-master` -> `squads/advisory-board/agents/mental-models-master.md` (Lattice — Munger)
- `@advisory-board:contrarian-strategist` -> `squads/advisory-board/agents/contrarian-strategist.md` (Singularity — Thiel)
- `@advisory-board:network-leverage-advisor` -> `squads/advisory-board/agents/network-leverage-advisor.md` (Nexus — Hoffman)
- `@advisory-board:anti-fragile-oracle` -> `squads/advisory-board/agents/anti-fragile-oracle.md` (Talus — Taleb)

### Copy Squad — Elite Copywriting

- `@copy-squad`, `/copy-squad` -> `squads/copy-squad/agents/copy-chief.md` (Quill — Copy Director)
- `@copy-squad:direct-response-master` -> `squads/copy-squad/agents/direct-response-master.md` (Halbert — DR)
- `@copy-squad:offer-engineer` -> `squads/copy-squad/agents/offer-engineer.md` (Schwartz — Offer)
- `@copy-squad:email-architect` -> `squads/copy-squad/agents/email-architect.md` (Bencivenga — Email)
- `@copy-squad:hook-specialist` -> `squads/copy-squad/agents/hook-specialist.md` (Ogilvy — Hooks)
- `@copy-squad:funnel-writer` -> `squads/copy-squad/agents/funnel-writer.md` (Brunson — Funnel)

### Data Squad — Data-Driven Strategy

- `@data-squad`, `/data-squad` -> `squads/data-squad/agents/data-chief.md` (Signal — Data Director)
- `@data-squad:growth-analyst` -> `squads/data-squad/agents/growth-analyst.md` (Ellis — Growth)
- `@data-squad:analytics-oracle` -> `squads/data-squad/agents/analytics-oracle.md` (Kaushik — Analytics)
- `@data-squad:retention-engineer` -> `squads/data-squad/agents/retention-engineer.md` (Murphy — Retention)
- `@data-squad:experiment-designer` -> `squads/data-squad/agents/experiment-designer.md` (Kohavi — Experiments)
- `@data-squad:clv-strategist` -> `squads/data-squad/agents/clv-strategist.md` (Fader — CLV)
