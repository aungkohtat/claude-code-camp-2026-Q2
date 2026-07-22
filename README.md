# claude-code-camp-2026-Q2

My work for the Claude Code Camp (2026 Q2) bootcamp by
[ExamPro](https://www.exampro.co).

## Project

Build a **Player Journey Agent** that plays a text-based MUD like a real player —
mapping the world and reporting where players get confused, blocked, bored, or
overpowered. We use **tbaMUD** (a maintained CircleMUD) as a safe test world.

## Layout

```
week0_explore/     preweek exploration: run the MUD, learn how to connect an agent
  infrastructure/  Docker setup for tbaMUD (port 4000)
  mud_manager/     Ruby SDK the agent uses to talk to the MUD over telnet
  docs/shred/      exploration notes
  CHALLENGES.md    week 0 checklist
week1_baseline/    baseline agent
week2_capable/     a more capable agent
docs/plans/        plan files
```

## Run the MUD (week 0)

```sh
cd week0_explore/infrastructure
docker compose up --build -d      # tbaMUD on localhost:4000
telnet localhost 4000             # or: nc localhost 4000
```

The first character you create becomes the admin (Implementor). Create a normal
character to actually play. See
[week0_explore/HOW_TO_PLAY.md](week0_explore/HOW_TO_PLAY.md) for details and
[week0_explore/docs/shred/](week0_explore/docs/shred/) for my notes.

## Requirements

Docker, a coding harness (Claude Code), Git + a GitHub account, and a
frontier-model subscription. See the bootcamp curriculum for the full list.
