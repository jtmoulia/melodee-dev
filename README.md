# melodee-dev

Dev tooling for working on [Melodee](https://github.com/keremimo/melodee-sample):
device driving, the ARM build farm, and the PR flow. Processes, not product.

MIT — reuse anywhere. Never contains secrets (tokens live in 1Password, not here).

## Layout

- `skills/device-drive/` — operating the MPC remotely (melodee-press grammar, Mixer track select, notice-catching loops)
- `skills/build-farm/` — Hetzner ARM builder lifecycle, git sync loop, race protocol
- `skills/pr-flow/` — cut lines, merge order, screenshot sets, ear-check gate
- `learnings.md` — running log, newest lesson on top
