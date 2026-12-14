---
name: build-farm
description: Native ARM builds on the Hetzner builder. Use when emulated builds are too slow or a second lane is needed.
---

# Build farm

Box: Hetzner `cax21` (hel1), created via `hcloud` (token in 1Password, manual
approval each use). Delete within ~20h. Verdict Dec 2026: native links in
~16 min vs 40+ emulated — worth it.

## Sync loop (repos are PUBLIC: anonymous https fetch, no keys on box)

```sh
git push <branch>                                   # both repos
ssh root@<box> "cd /work \
  && git fetch https://github.com/<you>/melodee-sample.git <branch> \
  && git reset --hard FETCH_HEAD \
  && git -C core fetch https://github.com/<you>/ellic-core.git <branch> \
  && git -C core reset --hard FETCH_HEAD"
```

`checkout <branch>` lands on stale rsync-era refs — always reset to FETCH_HEAD.
First sync: fix `git config --global --add safe.directory '*'` (root-owned
rsync'd dirs) and re-clone any broken shallow dirs (openblas had a stale
`shallow.lock`).

## Build

`make` runs INSIDE `melodee-builder`, never on the host:

```sh
docker run --rm -v "$PWD:/work" -w /work -e MELODEE_VERSION="<sha>" \
  melodee-builder sh -c 'make -j"$(nproc)"'
```

Timer-file pattern for comparisons (`date +%s > /tmp/<name>-start.txt`).
The script dies silently post-link — the binary's presence is the signal.

## Race protocol

Local emulated build vs box native: poll both log tails, first linker gets
installed on the device. Check tails, never `pgrep -f` (matches dockerd and
its own ssh line — use the `[x]` bracket trick if you must).

## Kill switch

No `at`/`cron` on the box image; systemd `--user` timer works (lingering on).
Needs a token on disk (0600) — get explicit approval for that tradeoff first.
