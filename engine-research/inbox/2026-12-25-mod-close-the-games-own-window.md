# A game closed on the pretend headset: ask the game's own window, not the "main window" (from Village, 2026-12-25)

On the OpenXR Simulator the process's "main window" can be the simulator's preview window, which lives inside the game's process. `CloseMainWindow()` then closes the
preview, the VR session ends in a running game, and in Village (REFramework) the game crashed on every such close: 118 of 118 since 2026-12-05 `[measured there]`.
Whether it happens in this game is `[hypothesis]`: check how the closes ended (exit code, a new dump).

- Where it is here: `dev-archive/archive/native-gen1/tools/re_takes.py` (archived; matters when it is taken out again).
- The cure there: `visceral-re8-vr/dev-archive/rebuild2/tools/close-game.ps1` asks the window by its class (`via` for the RE Engine; look the class of this game up), never
  the preview, and says `closed: clean` or `closed: CRASHED` with the exit code; `closetest.sh` tries it on a stand-in.
