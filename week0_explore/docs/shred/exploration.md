# Week 0 — Exploration Notes

## Running the MUD

The MUD is tbaMUD (the maintained CircleMUD successor). I run it with Docker:

```sh
cd week0_explore/infrastructure
docker compose up --build -d
```

It listens on port 4000. I connect with `telnet localhost 4000` or `nc localhost 4000`.

Game data lives in `infrastructure/lib` (bind mount, git-ignored). It's seeded
once from the image, so players and world state survive restarts. To start clean
I stop the stack and delete `./lib`.

## Characters I created

The first character on a fresh game becomes the admin (Implementor), like a root
account. I confirmed it with `score`:

- **admin** — Admin the Implementor, level 34, 500 HP. Used only for admin
  commands (`where`, `users`, `wizhelp`), not for playing.
- **dummy** — a normal level 1 warrior. This is the character used to play the
  game like a real new player.

Both survive a reconnect (I logged back in as admin and got the immortal MOTD).

## How the agent will connect

The agent doesn't talk raw telnet. The `mud_manager` Ruby SDK owns the socket:
it strips telnet control bytes, reads until the `> ` prompt, and handles login.
`Primitives` turns commands (move, look, score, etc.) into lines to send. The
agent layer will wrap these as tools.

This works well as an agent testbed because the game loop is the agentic loop:
read the room text → pick a command → send it → read the result → repeat.

## Still open

- How to score where players get confused / blocked / bored / overpowered.
- How the agent tracks its own progress (map + memory) — a Week 2 question.
- `mud_manager` can log in but can't create a character yet.
