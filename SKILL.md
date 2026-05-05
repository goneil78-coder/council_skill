---
name: Council
description: Multi-agent debate system. USE WHEN council, debate, perspectives, agents discuss.
---

# Council Skill

Multi-agent debate system where specialized agents discuss topics in rounds, respond to each other's points, and surface insights through intellectual friction.

**Key Differentiator from RedTeam:** Council is collaborative-adversarial (debate to find the best path). RedTeam is purely adversarial (attack the idea). Council produces visible conversation transcripts; RedTeam produces steelman + counter-argument.


## Workflow Routing

Route to the appropriate workflow based on the request.

**When executing a workflow, output this notification directly:**

```
Running the **WorkflowName** workflow in the **Council** skill to ACTION...
```

| Trigger | Workflow |
|---------|----------|
| Full structured debate (3 rounds, visible transcript) | `Workflows/Debate.md` |
| Quick consensus check (1 round, fast) | `Workflows/Quick.md` |
| Pure adversarial analysis | RedTeam skill (if installed) |

## Quick Reference

| Workflow | Purpose | Rounds | Output |
|----------|---------|--------|--------|
| **DEBATE** | Full structured discussion | 3 | Complete transcript + synthesis |
| **QUICK** | Fast perspective check | 1 | Initial positions only |

## Optional: Auto-routing per agent (skip if you don't have one)

If you have a model-tier router that picks `haiku`/`sonnet`/`opus` per task, call it before each Agent spawn (council members, sub-agents within rounds) and pass the result as the `model` parameter on the Agent tool call.

This section is **optional** — if you don't have a router, ignore it. The skill works without it; agents just spawn on whatever the default model is.

**How Gordy does it (for reference):**

```bash
bun ~/.claude/integrations/claude-flow/routing/tier.ts "<the task being delegated>"
```

Output is one line: `haiku`, `sonnet`, or `opus`. Decisions logged to `~/.claude/MEMORY/routing-log.jsonl` so cost/quality can be reviewed later. If the helper errors, it prints `sonnet` as a safe default.

The point: most council debates don't need Opus on every agent. Cheap models for fast positions, heavier models for synthesis. A router automates that picking.

## Context Files

| File | Content |
|------|---------|
| `CouncilMembers.md` | Agent roles, perspectives, voice mapping |
| `RoundStructure.md` | Three-round debate structure and timing |
| `OutputFormat.md` | Transcript format templates |

## Core Philosophy

**Origin:** Best decisions emerge from diverse perspectives challenging each other. Not just collecting opinions — genuine intellectual friction where experts respond to each other's actual points.

**Speed:** Parallel execution within rounds, sequential between rounds. A 3-round debate of 4 agents = 12 agent calls but only 3 sequential waits. Complete in 30–90 seconds.

## Examples

```
"Council: Should we use WebSockets or SSE?"
-> Invokes DEBATE workflow -> 3-round transcript

"Quick council check: Is this API design reasonable?"
-> Invokes QUICK workflow -> Fast perspectives

"Council with security: Evaluate this auth approach"
-> DEBATE with Security agent added
```

## Integration

**Works well with:**
- **RedTeam** — Pure adversarial attack after collaborative discussion
- **Development** — Before major architectural decisions
- **Research** — Gather context before convening the council

## Best Practices

1. Use QUICK for sanity checks, DEBATE for important decisions
2. Add domain-specific experts as needed (security for auth, etc.)
3. Review the transcript — insights are in the responses, not just positions
4. Trust multi-agent convergence when it occurs

---

**Origin:** Ported from Daniel Miessler's PAI v2.5 Council skill. See `README.md` for attribution and setup.
