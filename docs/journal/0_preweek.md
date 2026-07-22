# Preweek Technical Journal

## What I did

- Got tbaMUD running in Docker on `localhost:4000`.
- Created the admin (Implementor) character and a normal character, and played
  enough to see the player journey (start at the temple, find a guild, practice,
  fight weak mobs, rest to heal).
- Read the `mud_manager` SDK to see how an agent would connect over telnet.
- Looked at the agent architecture options below.

## Proof

Logged in as `admin` and ran `score` — the first character is the level-34
Implementor, which confirms the MUD is running and reachable on port 4000:

![admin score showing Admin the Implementor (level 34)](../../week0_explore/docs/screenshots/mud-score.png)

## Architectures I considered

1. An agent file with referenced docs (`AGENT.md`, `@docs/*.md`)
2. Agent Skills driven by a main agent
3. Filesystem subagents driven by a coding harness / Agent SDK
4. A workflow automation platform (e.g. n8n)
5. A generic AI Agent SDK
6. First-party LLM SDK + our own agentic loop
7. Raw REST APIs + our own agentic loop

## Why a full custom agentic loop

The simple "just hand the model an `AGENT.md`" approach breaks down for this task:

- **Memory** — markdown is a weak graph to traverse, and the agent never
  reliably re-reads it, so it forgets the world/player state.
- **Context** — stuffing everything into context is expensive and hits the
  "lost in the middle" problem.
- **Directive** — general guidance doesn't guarantee the agent stays on task.
- **Interfacing** — the MUD needs predictable interface skills, but a free agent
  will improvise (and try to write code) instead of using them.
- **Role** — the agent's role drifts without hard structure.

This task needs a reliable long-lived telnet connection, a real memory layer for
world + player state, goal decomposition (tasks, acceptance criteria, failure
conditions), and low token cost. Those are easier to control in code than in a
prompt. So the plan is option 6/7: our own agentic loop over a first-party SDK,
with the MUD wrapped behind the `mud_manager` interface.

## Goal

Build the agent (Boukensha) to complete an ambiguous goal — **reach level 5** —
like a real player, while staying cost-effective. Preweek proves the world runs
and I understand it; the loop gets built in Week 1.
