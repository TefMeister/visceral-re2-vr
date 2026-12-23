# Visceral — RE2 VR

A VR interaction overhaul for **Resident Evil 2 (2019)** in VR (praydog's
[REFramework](https://github.com/praydog/REFramework)) — motion-controller
weapon handling, manual reloads, hand-pose slide racking and pump action,
holsters, body IK and posture, and more: the game's guns and body handled
with your own hands.

> **Status (2026-12-23): on hold.** Visceral starts again from the plain game, one Resident Evil at a time: first
> [Village](https://github.com/TefMeister/visceral-re8-vr), then this one. What follows describes the mod before that.
>
> **The newest build is 0.4.0 (2026-10-11), the movement and combat
> overhaul, on the [Releases page](https://github.com/TefMeister/visceral-re2-vr/releases/latest).** Since then the
> left hand grips with its fingers, the slide and pump can be worked by hand, and the hands can be
> tuned per character and gun. In November the mod was rebuilt cleanly, layer by layer, and an
> options book is being made from the officer's own notebook in the game, hung in the world in front
> of you (not in a download yet). Newest (November, build 220, not yet worn): Claire's Matilda magazine sits in
> the palm, and the grenade launcher's drum turns by hand. Each build's notes are on its release page, and the `README.txt`
> inside the 0.4.0 zip has its install steps. The rest of this page describes the first release, 0.1.0.

## What the first release brought (0.1.0)

- **Torso straightening** — removes the twisted weapon-hold posture; the upper
  body faces forward while normal gait/breathing motion is kept.
- **Feet on the ground while aiming** — kills the ~10 cm body float of the VR aim
  pose (feet plant, knees bend); your hands, gun and where bullets land are
  untouched. Tunable (default 0.175 m).
- **Faster aim-walk** — while aiming you move at a normal pace instead of the
  vanilla aim-crawl, done by amplifying the game's own movement so walls still stop
  you and it stays analog. Aiming only; tunable (default 1.3×).
- **No crosshair** — hides the game's 2D reticle so it doesn't float in the VR view
  (on by default; toggle in the menu).
- **Cutscene & grab safety** — the body adjustments switch off during cutscenes,
  camera events, and the enemy-grab third-person camera.

Each has an in-game panel in the REFramework menu (toggles + sliders, usable with
the VR controller pointer). Tested on Leon and Claire.

## Install with Fluffy Mod Manager (easiest — pick features with no menus)

Prefer not to touch the REFramework UI? Grab the single **`Visceral-RE2-VR-*-Fluffy.zip`**
from the release — it's one download that shows up in Fluffy as a single
**"Visceral — RE2 VR"** entry, and each feature is a tick you turn on/off inside it.
No files to place by hand.

1. Set up **[REFramework](https://github.com/praydog/REFramework)** for RE2 with VR
   working (Fluffy does not replace this — REFramework is still required).
2. Drag the one `Visceral-RE2-VR-*-Fluffy.zip` into Fluffy, open the **Visceral —
   RE2 VR** entry, tick the features you want (the **Cutscene Safety (core)** one is
   recommended alongside any body feature), and hit apply.

(Advanced users can still install manually — see below.)

## Install

Visceral is a set of Lua scripts that run **on top of** praydog's REFramework — it
does **not** include REFramework or any game files.

1. Install **[REFramework](https://github.com/praydog/REFramework)** for RE2 with
   its VR support (its `dinput8.dll` in the game folder, plus the VR runtime dll —
   `openxr_loader.dll` or `openvr_api.dll` — for your headset). Confirm VR works
   first.
2. Download this release and copy its contents into your RE2 game directory: the
   **`reframework/`** folder (the four scripts land in `reframework/autorun/`) and
   **`re2_fw_config.txt`** (game root). The included config turns **first-person on
   by default** — required, since this is a first-person VR body mod.
   - **Fresh REFramework install:** just copy both; you're set.
   - **Already tuned your `re2_fw_config.txt`?** Don't overwrite it — instead set
     `FirstPerson_Enabled=true` in your own config (one line), or toggle FirstPerson
     on in the REFramework menu. (Overwriting would reset your other REFramework
     settings to defaults.)
3. Launch in VR and open the REFramework menu to find the **Visceral** panels; the
   features are on by default.

To uninstall, delete the `visceral_*.lua` files from `reframework/autorun/`.

## Choosing which features you want

Visceral is modular: each feature is its own independent script, and each has an
on/off toggle in its REFramework menu panel. You can have some features and not
others, two ways:

- **Easiest — toggle in-game:** open the REFramework menu and untick any feature
  you don't want. Nothing to install or delete.
- **Remove it entirely:** delete that feature's script file from
  `reframework/autorun/`. The others keep working on their own.

| Feature | Script file |
| --- | --- |
| Torso straightening | `visceral_spine_straighten.lua` |
| Feet on the ground while aiming | `visceral_foot_ground.lua` |
| Faster aim-walk (collision-safe) | `visceral_locomotion.lua` |
| No crosshair | `visceral_crosshair.lua` (+ `data/visceral/crosshair_config.json`) |
| Cutscene/grab safety (shared — recommended) | `visceral_cinematic_gate.lua` |

`visceral_cinematic_gate.lua` is shared: the body features use it to switch
themselves off during cutscenes and the enemy-grab camera. They still run without
it — they just won't auto-pause in those moments — so keep it unless you have a
reason not to.

Each release is a **single complete package** (all current features). Install the
latest one; you never need to stack older versions or apply updates in order.

## Where this comes from

Visceral is the successor to our shipped mod
[ARCADE CONTROLS for RE2 VR](https://www.nexusmods.com/residentevil22019/mods/2640)
(final release v1.5.0), which grew out of Andyalpa's RE2VRMODRELOADED. That
lineage taught us everything — and it is exactly why this rebuild exists:
**every line of Visceral is written from scratch.** It is not a fork of
RE2VRMODRELOADED, and it does not reuse code from our own Arcade Controls
either. Prior art — including our own old mod — is studied and credited, never
copied; the Arcade Controls repositories stay frozen as study material. What
carries over is the knowledge: the engine dossier, the field notes, and the
lessons written down along the way.

## What you will need

- Your own legitimate copy of **Resident Evil 2 (2019)** (this mod contains
  **no** game files).
- [REFramework](https://github.com/praydog/REFramework) (the RE2 build, with
  its VR support).
- A PC VR headset via SteamVR/OpenXR (Quest over Link/Virtual Desktop works).

## The folders for Visceral — RE2 VR

Everything for this project lives in six folders, each with one job — so
you always know where to look. You are in **`mod/`**.

| Folder | What lives here |
| --- | --- |
| **`mod/`** ← you are here | The mod itself — releases only. |
| [`dev-archive/`](../dev-archive/) | Full development history — snapshots, probes, dead ends, raw recon. |
| [`modding-notes/`](../modding-notes/) | Readable field notes / progress ledger. |
| [staging/visceral-re2-vr](https://github.com/TefMeister/staging/tree/main/visceral-re2-vr) 🔒 | **Private** — unverified WIP builds, cross-machine handoff. |
| [`engine-research/`](../engine-research/) | Distilled engine reference (dossier) + reusable VR RE playbook. |
| [`external-research/`](../external-research/) | Ongoing public-research leads, gathered separately from hands-on modding work. |

## Credits, scope, and legality

Non-commercial fan project; requires an owned copy; redistributes no original
assets. We credit everyone whose work this builds on — see
[`CREDITS.md`](CREDITS.md) — and we honour correction/removal requests from
rights holders promptly.

## Contributing & policy

See [CONTRIBUTING.md](CONTRIBUTING.md) — how we credit and link sources, our
**study-everything-public but write-our-own-code** rule (we copy no one else's
source code or files, any license or price), the terms for reusing our work
(free, with credit), and how to request a correction or removal.
