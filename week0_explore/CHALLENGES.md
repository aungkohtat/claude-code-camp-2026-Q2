# Week 0 — Challenges

Preweek exploration checklist. Notes in [`docs/shred/`](./docs/shred/).

## Done

- [x] Run tbaMUD in Docker on port 4000 (`infrastructure/docker-compose.yml`)
- [x] Connect over telnet / nc
- [x] Create the first (admin) character — level 34 Implementor, verified with `score`
- [x] Create a mortal play character (`dummy`, level 1 warrior)
- [x] Read the `mud_manager` SDK to understand how the agent will connect

## To do

- [ ] Run `bin/convert-world` and check the JSON world map
- [ ] Smoke-test a live `mud_manager` session against `dummy`
- [ ] Build the minimal loop: login → look → move → confirm the room changed
- [ ] Decide how to score confused / blocked / bored / overpowered players
- [ ] Design how the agent remembers its progress (map + memory) — Week 2

## Note

`mud_manager` can log in but can't create a character yet.
