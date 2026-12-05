---
id: agent-permission-modes
title: "Agents run with their own permission checks on unless a person turns them off for a call"
status: draft
---

## Description

**Re-checked on `origin/main` (`db8afa5`), 2026-11-23.** Items 1 and 2 are
still present; ten adapters pass an approval-bypass option, and the Claude
adapter does not. Item 3 changed: the critique and synthesis rounds now
have 60 and 120 second limits, but the first fan-out and the debate rounds
have none, and there is no cap on the number of agents. Item 4 was not
re-checked.

Source: the cross-platform agent-access review of 2026-11-22 (summary in `growth-platform/docs/product/strategy/08-agent-access-across-platforms.md`). Read on a developer checkout at `14e12c0 (main)`, which may differ from what is deployed. Claims marked *reported* were not re-read by the lead auditor; reproduce each with a failing test before fixing it. This is a to-do, not yet scheduled.
Consilium is a local orchestrator; its MCP server (`src/mcp/server.ts`,
13 tools) fans a message out to the coding agents found on the machine.

1. **Every agent is started with its permission checks disabled
   (confirmed).** `src/core/adapters/defs.ts` passes each tool's
   skip-approval option (lines 31, 47, 64, 76, 105, 120, 135, 149).
   Council and debate modes send one message to all detected agents.
   Pasted or scraped text containing instructions therefore reaches shell
   access through several agents at once.
2. **The "checkpoint" trust level is ignored over MCP (reported).** The
   workflow runner pauses only when given a checkpoint callback, and the
   MCP entry point passes none.
3. **No timeout or cap on fan-out (reported),** in time, agents or spend.
4. **Results are unbounded and the README lists 7 of 13 tools
   (reported).** Dependencies are unpinned.

**Shipped 2026-11-23:** items 1 and 2 over MCP (pull request #2). Agents start read-only over MCP unless `CONSILIUM_MCP_WRITE_AGENTS` names them, set in the server environment and not per call; checkpoint workflows are refused over MCP. The TUI still starts agents with full access. Items 3 and 4 are still open.

## Acceptance Criteria

- [AC-001] By default each agent is started in its read-only or plan mode, with no option that disables its approval prompts.
- [AC-002] Running an agent with write access is chosen per call by a person, for named agents, and is recorded.
- [AC-003] A workflow whose trust level is "checkpoint" pauses after each step when run over MCP, or is refused there.
- [AC-004] Each call has a time limit and a maximum number of agents.
- [AC-005] Session and result listings are paginated.
- [AC-006] The tool documentation is generated from the registered tools.
