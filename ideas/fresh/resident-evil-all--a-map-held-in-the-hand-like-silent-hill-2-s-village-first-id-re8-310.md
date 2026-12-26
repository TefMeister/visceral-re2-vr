# A map held in the hand, like Silent Hill 2's (Village first) `[ID RE8-310]`

Order: 8006
From: the ideas repo, `games/resident-evil-all.md` (<https://github.com/TefMeister/mod-ideas/blob/main/games/resident-evil-all.md>), copied 2026-12-26

`[raw]` · `[not judged]` — *unchecked against any game*

**Tefa, 2026-12-26 (picking from the numbered list):** *"paper map done in blender"*

**RE4 check (checked against RE4's exe 2026-11-20, static, `visceral-re4-vr/dev-archive/recon/2026-11-20-fourth-live/reader-ideas-9-and-8.md`):** the map has its own camera (`MapGuiCameraController`) drawing into a texture held by `MapRTTHolderGuiBehavior` (render-to-texture). `[looks doable]` in principle (the picture exists as an engine texture), `[hard]` today (needs our VR layer to put it on a quad).

**Tefa 2026-11-20 (RE4): "maybe, if re8 succeeds in this"** — waits for Village's.

> "ideas for all re games, but starting with re8, hand held maps like Silent hill 2 does. A zoom in, B zoom out, RS to move the map, RT+B floor up, RT+A floor down."

Verbatim record: [`inbox/2026-11-09-re-handheld-map.md`](../inbox/2026-11-09-re-handheld-map.md)

**What it'd take:** show the game's own map screen on a flat panel held in a hand instead of full screen (render the map UI to
a texture and draw it in the world), then route the buttons: A / B to the map's zoom, the right stick to its pan, RT + B / RT + A
to its floor change. Village first, then RE2 and RE3 (all RE Engine, so the panel can be shared). Not checked: whether the map
can be drawn while the game keeps running rather than paused.
