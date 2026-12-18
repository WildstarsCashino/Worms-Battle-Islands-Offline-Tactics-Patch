# Worms: Battle Islands — Offline Tactics Patch

**Community release v0.10** for PPSSPP, USA PSN v1.01 (**NPUH10045**). An independent, experimental CWCheat patch that enables offline Tactics against CPU opponents and restores progression without an online match.

## Features

- Play Tactics offline against one to three CPU opponents.
- Randomized CPU islands with distinct facilities.
- Capture a chosen opponent's facility after a complete victory.
- When your unlocked island is full, choose an existing facility to replace or keep your buildings and queue the reward.
- A victorious CPU can capture one of your facilities after a complete defeat.
- A complete human Tactics victory awards 50 rank XP and 50 island XP.
- v0.10 adds visible total rank XP, island XP, and XP to next rank in Statistics; both totals also appear on the Rank results screen.
- Previously saved XP is preserved; no XP reset or retroactive grant.
- Includes the worm name-rendering fix.

## Download and installation

Download the ZIP from [Releases](../../releases).

1. Back up your normal PSP savedata and any existing cheat INI.
2. Close the emulated game.
3. Extract the ZIP and place `NPUH10045.ini` in PPSSPP's `PSP/Cheats/` folder.
4. Enable cheats and all six patch entries.
5. Launch the game from the title screen with normal savedata; do not resume old patched save states.
6. Open Statistics to check the XP display, then play a fresh offline Tactics match.

See [Readme.txt](Readme.txt) for detailed behavior, limitations, validation and rollback guidance. The INI is the actual patch source; [Patch assembly.txt](Patch%20assembly.txt) lists the installed MIPS instructions.

## Compatibility and testing

Revision-specific; other versions and regions are unverified. The author reports that v0.10 appears to work in live testing. Automated tests in a MIPS interpreter using archived RAM snapshots covered progression, capture, replacement and the XP display. This remains experimental; back up your saves and use offline only.

No game ROMs, original game executable, save states, or emulator binaries are included. Worms and Battle Islands belong to their respective rights holders. This project is not affiliated with Team17 or the PPSSPP developers.
