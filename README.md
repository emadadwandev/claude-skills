# Claude Skills

A collection of Agent Skills for Claude (Claude.ai, Claude Code and the Claude API).

## Skills

| Skill | What it does |
|---|---|
| [`logic-audit`](./logic-audit/SKILL.md) | Audits any codebase (backend, web, iOS/Android) for **logic errors** and **unneeded database/API calls**. It learns the system's intended logic first, then traces and simulates real flows end to end. It doesn't do linting or syntax checks. |

## logic-audit at a glance

1. **Scope and stack detection:** NestJS, Laravel, Prisma, Next.js, Vue, Flutter and more.
2. **Learn the design truth:** builds numbered business rules from PRDs, tests, schema and validation.
3. **Map the system:** routes, jobs, webhooks, stores, screens, platform branches.
4. **Trace flows:** UI → state → API → guard → service → DB → response → UI.
5. **Simulate:** boundaries, states, permissions, time zones, concurrency, failures, iOS vs Android. Runs real scratch tests with query logging where possible.
6. **Checklists:** logic errors and wasted DB/network work (N+1, duplicate fetches, in-memory filtering, duplicate client requests…).
7. **Verify, then report:** every finding has `file:line`, a scenario, expected vs actual, and a confidence level (Confirmed / Traced / Suspected).

📄 **See a [sample report](./logic-audit/examples/sample-report.md)** to know what the output looks like.

## Installation

### Claude Code
```bash
git clone https://github.com/emadadwandev/claude-skills.git
cp -r claude-skills/logic-audit ~/.claude/skills/        # personal
# or
cp -r claude-skills/logic-audit .claude/skills/          # per project
```

### Claude.ai
Zip the `logic-audit` folder and upload it under **Settings → Capabilities → Skills**.

## Usage

> Run a logic audit on the orders module.

> Audit this PR for logic errors and extra database queries.

## License

MIT. See [LICENSE](./LICENSE).
