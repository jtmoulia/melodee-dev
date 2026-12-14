# Session learnings — driving Melodee on the MPC (Dec 2026)

Local-only notes (stays in `.local/`, never committed). The why behind the
commands, so future sessions don't re-derive them.

## Remote control (`device.py ctl melodee-press ...`)

The app exposes a full remote-press surface in
`src/melodee/melodee_app.cpp` (`command()` → `presses` queue, consumed on the
lights tick). No screen taps needed; everything below is proven working:

- `shift+<button>`, `shift+padN` — Shift held around the press (kind 0/2,
  top bit / `held+1`). This is how Shift+Chop is driven. **Shift IS
  injectable** — earlier assumption otherwise was wrong.
- `hold-X` / `release-X` — hold a button or pad across presses
  (`hold-pad-bank`, `hold-pad-fx`, `release-pad-fx`, `hold-pad5`...).
- `k1=64`, `shift+k3=64`, `fader=V`, `wheel+N` — pots/fader/wheel.
- Button names are lowercase-with-dashes of `SurfaceButton` names in
  `base/src/surface/controls.h`: `chop`, `pad-bank`, `pad-fx`, `knob-fx`,
  `top-left/middle/right` (= B1/B2/B3 = F1-F3 above the screen), `sample`,
  `seq`, `stop`, `play`, `mute`, `16-levels`, `sample-select`, ...
- `padN` (1–16) plays/selects depending on context; on the Mixer pads ARE
  tracks 1–16 (`track_count = 16`, `core/src/melodee/model/limits.h`).

## Navigation that works

- Stage tabs (ZONES/TRIM, PLAY, FX/SENDS/...) are B1/B2/B3 = top-left/middle/right.
- **Pad-bank is momentary, not a toggle**: hold + pad. On kit/sampler tracks
  pads 1–8 switch banks A–H (`sampler_banks = 8`), never tracks
  (`track_pad()` in `src/melodee/shell/pad_bank.cpp`).
- **Track select = the Mixer**: open with Pad FX + Knob FX together
  (`FxChord::Mix`, `src/melodee/shell/mix_hub.h`) via
  `hold-pad-fx` + `hold-knob-fx`, release both, then `padN` picks track N.
  `sample` returns to the Stage.
- The Mix hub / `PageId::Mixer` is NOT in B3's stage cycle (SENDS/FX/... only).
- "Shift + Step 4 opens the Mixer" (tools.cpp) is Move-hardware steps —
  not reachable from MPC remote. Don't chase it.

## Screenshots with banners

- Notices live ~1500 ms (`overlays.cpp`). Press then screenshot back-to-back;
  `device.py screenshot` already sleeps 0.4 s after requesting. 3/3 catch rate.
- Stage into `/tmp/pr162/` (or `.local/`); PR shots need the banner IN frame.

## Device facts

- MPC at 192.168.155.1 (USB RNDIS); `/etc/hosts` has melodee.local +
  mpc-sample.local (multicast mDNS is broken from here; unicast to :5353 works).
- SSH key `~/.ssh/mpc_sample_client_ed25519`; Developer Mode SSH on firmware 1.4.
- **install-sd + start restarts the app and loses UNSAVED state.** Save the
  project on-device first (user's MEDLEY project held the keygroup; a restart
  mid-session is how we learned this).
- Card projects: `/media/6538-A200/Melodee/Projects/*.mldp` (check with
  `strings` for sample/engine names; BusyBox `head` needs `-n N`).

## Builds

- Local: `make` runs INSIDE `melodee-builder` (qemu-arm64) via `./build.sh`;
  `pgrep -f make` also matches dockerd and `pgrep -f 'make -j'` matches its
  own ssh command line — check the log tail, never pgrep (use the `[x]`
  bracket trick if you must).
- Hetzner box (cax21 hel1): push-then-clone beats rsync (rsync carries broken
  shallow git dirs — openblas needed re-clone; `git config safe.directory`).
- Box build script runs `docker run ... melodee-builder sh -c 'make -j$(nproc)'`
  — never bare `make` on the host. Timer file pattern for worth-it comparisons.
- Git sync loop (repos are PUBLIC so the box pulls anonymously over https):
  commit, push branch, box `git fetch <https-url> <branch>` +
  `git reset --hard FETCH_HEAD` (superproject AND submodule; rsync dirt is
  superseded). `git checkout <branch>` lands on stale rsync-era refs —
  always reset to FETCH_HEAD.
- Verdict Dec 2026: native box links in ~16 min vs 40+ emulated. Worth it.
- Kill switch: systemd --user timer (lingering on), needs token on disk.

## Process

- Core PR first, then refresh sample's `core` pointer to the merge commit
  (GitHub has no cross-repo deps; squash-merges dangle the old pointer).
- Cut line for issue 162 lives at core `7fd1cc9` (keygroup-only).
- Main stack: c1 toggle, c2 ring, c3 per-sample (+core pointer to tip),
  c4 override-lift. Carve mixed trees with the /tmp/keep pattern: back up
  files, checkout, re-apply per commit (hand-split entangled hunks).
  Pre-PR branches are mutable: push early, amend + force-push if the build
  complains.
- Draft PR bodies in `/tmp/pr-*.md` (ephemeral — promote to the package);
  post only after ear-check + screenshots.
- Undo is session-only (`edits` cleared on load) — say so, don't apologize.
- Reinstall-restart preserves live track state; the on-disk project can lag
  what's playing (PPFM said Note On, the lid was One Shot).
