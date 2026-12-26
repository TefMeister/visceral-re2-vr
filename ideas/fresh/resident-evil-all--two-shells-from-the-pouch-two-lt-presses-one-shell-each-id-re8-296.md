# Two shells from the pouch: two LT presses, one shell each `[ID RE8-296]`

Order: 8005
From: the ideas repo, `games/resident-evil-all.md` (<https://github.com/TefMeister/mod-ideas/blob/main/games/resident-evil-all.md>), copied 2026-12-26

`[raw]` · `[looks doable]` — *not checked yet: the two-shell grab and the LT insert are already built in Village, RE2 and RE3*

**Tefa, 2026-12-26 (picking from the numbered list):** *"no LT presses, automatically loads 2 shells with hand animated to push in the shells"*

**RE4 check (checked against RE4's exe 2026-11-20, static, `visceral-re4-vr/engine-research/inbox/2026-11-20-pd-mod-ideas-against-the-exe.md`):** each weapon is `AtOnce` or `EverySingle` (`Gun + 0x1a0`); an `EverySingle` gun already reloads shell by shell in its own loop. `[looks doable]` for those; an `AtOnce` gun would need the count set directly without the game's animation.

**RE4 live read (2026-11-20, in the game, `visceral-re4-vr/modding-notes/2026-11-20c-lm-player-objects-ideas-reads-right-eye.md`):** the handgun and gun 5402 are `AtOnce`. No shotgun in the save (the shotguns are weapon IDs 4100, 4101, 4102, 6001, 6100); read them after unlock-all. `[verified-live, n=1]`

> "Shotgun shells, when coming from the pouch with 2 shells in hand, need 2 presses of LT one after another to insert them."

With two shells in hand from one pouch grab, the first LT press should put in one shell and a second press the other,
rather than one press loading both.

**What it'd take:** the LT insert takes one shell from the hand per press and keeps the second docked at the port.

Verbatim record: [`inbox/2026-11-02d-re-games-pistol-smoothing-and-two-shell-lt.md`](../inbox/2026-11-02d-re-games-pistol-smoothing-and-two-shell-lt.md)

---
