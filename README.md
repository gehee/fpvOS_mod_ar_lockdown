# Lockdown

An AR game for fpvOS goggles, made with [fpvOS ModKit](https://github.com/gehee/fpvOS_modkit) 2.

![Lockdown](cover.jpg)

**How it is played:** Security machines come in waves. Stand in the air and turn to face them: the gun fires by itself, or with USER1 (its option Fire); with Auto Aim it finds them too. One that takes aim is put off by a hit. Made for a room, without a GPS; larger with one. Leave the quad still for 2 s before you arm. It cannot see walls or people.

**Options:**

| | |
|---|---|
| Fire | AUTO: by itself, at what you face. USER1: with that Betaflight button. A press is a shot, held it keeps firing. |
| Auto aim | ON: the gun turns by itself to what is in the picture, first to one that takes aim. No hit counts double. |

**Runs on:** Caddx Ascent VRX Pro (fpvOS with ModKit 2).

**It comes with fpvOS:** there is nothing to put on. A newer version is released here, and the fpvOS Companion offers it
as an update.

**Make your own from it:** give it another `id` and `name` in `mod.json` first. `main.luau` starts the game, the other `.luau` files are its parts; `mod.json` says what it is and its options; `sounds.json` its sounds; `assets/` its own models and pictures (made by kestrel-gnd's `tools/mods2/make_lockdown.py`).

A mod cannot see trees, wires or people. Fly where it is safe and allowed.

MIT licence (`LICENSE`).
