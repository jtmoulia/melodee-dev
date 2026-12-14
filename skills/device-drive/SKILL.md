---
name: device-drive
description: Operate the Melodee MPC remotely for testing. Use when installing builds, capturing screenshots, or driving UI flows on-device.
---

# Device drive

Device: MPC Sample (firmware 1.4, Developer Mode SSH). Reach: USB RNDIS
`192.168.155.1` (host route `enp0s20f0u1i*`), `melodee.local` via `/etc/hosts`
(multicast mDNS is broken; unicast to port 5353 answers).

## Install + start

```sh
python3 device.py install-sd        # copies build/melodee to the SD card
python3 device.py start             # launches on device (sample-base active)
python3 device.py status            # "Melodee is active"
```

`install-sd` needs no approval. SSH key `~/.ssh/mpc_sample_client_ed25519`.

## Remote surface

`python3 device.py screen.png` grabs 320x240. Full grammar lives in
`src/melodee/melodee_app.cpp` command(): `melodee-press <button>`,
`shift+<button>`, `shift+padN`, `hold-X`/`release-X` (X = button), `k1=`,
`fader=`, `wheel±`. Button names are lowercase `SurfaceButton`
(`base/src/surface/controls.h`): `chop, pad-bank, pad-fx, knob-fx,
top-left/middle/right` (= K1..K3), `sample, seq`.

SHIFT is fully injectable (`shift+chop` etc.) — the old "no surface Shift"
assumption was wrong; never gate device-test plans on it again.

## Finding things on-device

- `pad-bank` is momentary, `sampler_banks = 8` (pads 1–8 switch banks on kits).
- Tracks: `mixer` needs `hold-pad-fx` + `hold-knob-fx` together
  (`FxChord::Mix`, `src/melodee/shell/mix_hub.h`); on Mixer, pads ARE tracks.
- `top-middle` → PLAY; `sample` → back to Stage.
- Paged cards: `Program ... N/M` arrows top-right; `k1=` toggles the focused card.

## Browser

- `wheel+N` / `wheel-N` scroll; `wheel-push` enters folders AND loads files
  (it stays in the browser — cancel out to see the load land). JUMP shows position.
- The cursor persists between visits — recount every time, never assume Starred.
- PREVIEW defaults on and auditions through the speakers; `top-middle`
  toggles it. Kill it before navigating.

## Trust but verify

- Notices live 1500ms — press, sleep ~1, screenshot immediately.
- After `install-sd` + `start`, confirm the new binary is really running
  (small `frames=` plus a behavior/banner fingerprint) before trusting a test.
- A full device reboot (logo) under heavy host load is USB power sag, not a
  code crash — userspace can't reboot the box. Retest with the host idle.

## Gotchas

- A restart does NOT wipe live state; the on-disk project can lag what's playing.
- Undo is session-only (`edits` cleared on load).
