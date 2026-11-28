# XERO QUEST

A 16-bit side-scrolling platform game written in x86 assembly
(NASM, DOS `.COM`, VGA mode 13h), built for the COAL semester project.

## Team

Section: BSCS-3D

| Member | Roll no. | Modules | Work |
|---|---|---|---|
| Uzair | 25F-0683 | 1–5 | Program skeleton and build, VGA mode 13h and colours, level map and tile drawing, sprites, off-screen frame buffer |
| Huzaifa | 25F-0798 | 6–10 | Camera and scrolling, keyboard interrupt handler, timer and game clock, player movement and physics, collision detection |
| Ammar | 25F-0686 | 11–15 | Enemies and shells, blocks, coins and power-ups, score, health, lives and HUD, game states and screens, win, lose, restart and clean exit |

The team line on the title screen is the `s_team1` string in `quest.asm`.

## Files

| File | Contents |
|---|---|
| `quest.asm` | All code: interrupt handlers, drawing, physics, enemies, states |
| `level.inc` | The 60×12 level map (readable characters) and the enemy start table |
| `art.inc` | Original 16-pixel-wide sprites and tiles, one character per pixel |
| `BUILD.BAT` | Builds `MARIO.COM` inside DOSBox |
| `MARIO.COM` | The ready-to-run executable |

## Build and run

Inside DOSBox (or DOSBox-X), with NASM on the path:

```
BUILD
MARIO
```

`BUILD.BAT` runs `nasm -f bin quest.asm -o MARIO.COM -l MARIO.LST`.

It was tested with NASM 0.98.38 (DOS) inside DOSBox-X. The program uses
only 8086 instructions.

**Speed:** one game frame costs about 97,000 instructions. With the DOSBox
default of `cycles=3000` this is just enough for 30 frames per second.
For headroom, set `cycles=10000` (or `cycles=max`) in the `[cpu]` section
of the DOSBox config, or press Ctrl+F12 a few times while the game runs.

## Controls

| Key | Action |
|---|---|
| Left / Right | Walk |
| Left Shift (held) | Run |
| Space (or Up arrow) | Jump (hold for a higher jump) |
| P | Pause / resume |
| Esc | Back to title; on the title it exits |
| Up / Down, Enter | Menu |
| **F1** | Debug: set the time to 5 seconds |
| **F2** | Debug: set coins to 99 |

## How the manual's requirements are met

| Manual item | Where in `quest.asm` |
|---|---|
| .COM skeleton, EQU constants, clean exit | top of file, `start`, `quit` |
| Mode 13h, colours, `PutPixel`, `FillRect` | `SetPalette`, `PutPixel`, `FillRect`, `ScreenOffset` (y×256 + y×64) |
| Level map, `DrawTile`, `DrawMap`, `GetTile` | `level.inc`, `DrawMap`, `GetTile`, `SolidAt`, `SetTile` |
| Original map and working map, block-move restore | `origmap` / `workmap`, `ResetLevel` (`rep movsb`) |
| Sprites with mirroring and clipping on all 4 sides | `DrawSprite` (colour 0 is transparent) |
| Off-screen frame buffer | `InitMemory` (INT 21h 4Ah shrinks to 64 KB, 48h allocates 64,000 bytes), `ClearFrame` (`rep stosw`), `Present` (`rep movsw`) |
| Camera and scrolling rules (Section 5.3) | `UpdateCamera`, `DrawMap` (camera÷16 and camera mod 16) |
| Own keyboard ISR, key-state table, E0h handling, EOI | `kbisr`, `keys[128]`, `hits[128]` |
| Own timer ISR, game speed from the timer | `timerisr`, `WaitTick`; the PIT runs at 30 Hz and the BIOS handler is still called 18.2 times a second |
| 8.8 physics, variable jump, friction, run | `UpdateHero`, `Accelerate`, `Friction`, `AddVel` |
| Tile collision, one axis at a time | `UpdateHero`, `HeroWallAt` |
| Rectangle overlap, stomp test | `Overlap`, `CheckHeroEnemies` |
| Enemy records, walker and shellbug, shell rules | `UpdateEnemy`, `EnemyFall`, `EnemyBlocked`, `ShellHits` |
| Blocks, coins, power-up | `HitBlock`, `TilePoint`, `UpdateItems`, `CheckHeroItems` |
| 32-bit score with ADD/ADC, decimal by repeated ÷10 | `AddScore`, `NumToStr` |
| Stomp chain table | `chaintable`, `ChainScore` |
| State machine with a jump table | `statetable`, `mainloop` |
| Death, life lost, win, level complete, game over | `KillHero`, `StateDying`, `StateLifeLost`, `StartWin`, `StateWin`, `StateDone`, `StateGameOver` |
| Restore vectors, timer rate and text mode on exit | `UnhookInterrupts`, `quit` |

Every procedure has a comment block (purpose, inputs, outputs, registers
changed). Inputs are passed on the stack, the callee removes them with
`ret n`, and every register that is not a return value is saved and
restored.

## Deviations from the manual (please read)

- **Original names and artwork.** The rules are the manual's, but the
  characters are our own. The plumber hero is a small explorer, the Goomba
  role is a purple **walker** blob, the Koopa role is a red **shellbug**
  beetle, the mushroom is a green **power gem**, "?" blocks are gold
  **bonus blocks**, and pipes are stone **pillars**. The game is called
  XERO QUEST on screen; the executable is `MARIO.COM` as the manual
  requires.
- **Position format.** Velocities are 8.8 as specified. Positions are
  16.8 (a fraction byte plus a 16-bit pixel word), because the 960-pixel
  level does not fit in an 8-bit whole part.
- **Timer.** The PIT is set to 30 Hz (divisor 39773) so the physics
  constants from Appendix A.5 can be used unchanged. The original rate is
  restored on exit.
- **Jump feel.** A quick tap of Space used to be cut on the very first
  frame, which gave a 2–3 pixel hop that looked like no jump at all. Now
  (constants in `quest.asm`):
  - the cut-off only applies after `JUMP_MIN` = 6 frames, so a tap gives
    a hop of about 2 tiles and holding still gives the full 3.8 tiles;
  - a press up to `JUMP_BUFFER` = 6 frames before landing still jumps;
  - a jump is still allowed for `COYOTE_TIME` = 4 frames after walking
    off a ledge.

  There is still no double jump.
- **Win sequence.** No castle is drawn. The hero slides down the pole,
  walks right for one second and then disappears.
- **Limits.** One power gem and one coin-pop animation can be active at
  a time.

## Bonus features

- Walking animation for the hero, walkers and shellbugs.
- Clouds scroll at half the camera speed (depth effect).

## Known limitations

- No sound.
- The text uses the BIOS 8×8 font (INT 10h, AX=1130h), copied into the
  program at start.
