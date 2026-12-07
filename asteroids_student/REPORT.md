# EEL 5722 Final Project Report
## Two-Player Asteroids on a BRAM-Programmable Game Engine (Digilent Basys 3)

*Author: Daniel Vu  ·  Date: 12/6/2026*

> Draft report in Markdown. Export to PDF for submission (e.g. VS Code
> "Markdown PDF", or `pandoc REPORT.md -o REPORT.pdf`; run it from this
> folder so the images resolve). Sections marked
> **[TODO]** need board photos / screenshots taken on the hardware.

---

## Abstract

This project implements a two-player Asteroids game on the Basys 3
(Artix-7 XC7A35T) as a *data-driven hardware game engine*. Ships, rocks, shots,
key mappings and collision rules are not hard-coded in Verilog: they are
records in a 2048 × 32 block-RAM ROM compiled from a JSON game description.
A fixed sequencer updates up to 64 objects once per frame during vertical
blanking, and a line-based renderer draws 640 × 480 @ 60 Hz VGA without a frame
buffer. The design meets timing at 100 MHz (WNS +0.473 ns, WHS +0.081 ns, no
failing endpoints). It uses 15.8 % of the LUTs, 5.4 % of the flip-flops and
5 of 50 block-RAM tiles. The worst-case game update is 13 182 clocks, 9.4 % of
the 140 800-clock blanking budget. Changing a rule changes exactly one ROM word
and no RTL. Three extra difficulty levels fill the empty directory slots 1–3
with data only.

## 1. Introduction

Two ships share one screen and one keyboard (P1: W A S D + F, P2: arrows +
Enter). Shooting a large rock splits it into two medium rocks, a medium rock
into two small ones, and a small rock disappears. Points are 1 / 2 / 3 per rock
size and 5 for hitting the other ship. Each player has three lives with a
one-second shield after a respawn, the arena wraps on all four sides, and a
round ends at 60 points or 0 lives.

The engine knows nothing about Asteroids. Every frame it performs the same
passes over whatever game tables are loaded: prepare timers, apply inputs,
move objects, handle edges, test collisions and apply matching rules, reload
the wave, and check for the end of the round. The completed modules (Tasks 1–9)
are the datapath and I/O blocks every game depends on.

## 2. Design Considerations

| Requirement | Decision |
|---|---|
| One 100 MHz clock domain | All pixel-rate logic uses a 25 MHz clock *enable* (`pix_ce`, 1 clock in 4), not a derived clock. |
| No frame buffer | The renderer fills 32 line slots during the horizontal blanking before each line, from `scan_tick`/`scan_y`. |
| Game state changes only off-screen | The engine starts at `frame_tick` (line 480, pixel 0) and must finish before line 524. |
| BRAM with 1-clock latency | Every memory access takes two sequencer states. Datapath blocks see only registered operands (`a_rec`, `b_rec`). |
| Signed geometry without overflow | Coordinates are signed 11-bit and sizes unsigned 10-bit. All sums and comparisons are done in 13-bit signed arithmetic, and stored results are truncated back to 11 bits. |
| Asynchronous inputs | Buttons and PS/2 lines go through two-flip-flop synchronisers. Buttons are debounced over 2^20 clocks (10.5 ms). PS/2 lines are glitch-filtered. |
| Changeability | Rules, speeds, points, lives and colours live in the ROM. Only `gamec.py` and a BMG regeneration are needed to change the game. |

## 3. Architecture and Calculations

### 3.1 Module hierarchy

```
top_basys3
├── button_debounce ×5 (Task 2) → game_select
├── ps2_rx (Task 3) → kbd_state (Task 4)        keys[9:0]
├── sevenseg → binary2bcd ×2 (Task 8)
└── game_core
    ├── vga_timing (Task 1)                     pix_ce, frame_tick, scan_tick, scan_y
    ├── game_logic → game_loader, game_engine
    │     └── ge_units: ge_collide (5), ge_boundary (6), ge_split (7),
    │                   ge_response, ge_spawn (provided)
    ├── game_rom  (game_rom_bmg: 2048×32 single-port ROM)
    ├── obj_ram   (obj_ram_bmg: 64×96 true dual-port RAM)
    └── vga_render → hud_digits (Task 9), binary2bcd ×2 (Task 8)
```

### 3.2 Timing margin (update budget)

- Budget: lines 480–523 = 44 lines × 800 pixels × 4 clocks = **140 800 clocks**.
- Compiler's guaranteed upper bound for game 0 (`game_data/memory_map.txt`):
  prep 117 + input 1 117 + move/collide 11 625 + wave 321 = **13 182 clocks**.
- Margin: 140 800 − 13 182 = 127 618 clocks, so **90.6 % of the budget is
  unused**. The kit documentation reports that the longest update measured
  while playing is under 1 800 clocks, about 1.3 % of the budget.
- All three bonus levels have the same bound, 13 182 clocks (9.4 %).

### 3.3 Memory use

| Memory | Organisation | Bits | Used |
|---|---|---|---|
| Game ROM (`game_rom_bmg`) | 2048 × 32, single port, 1-clock latency | 65 536 | 143 words with game 0 only (7 %); 560 words with the four-slot level ROM |
| Object RAM (`obj_ram_bmg`) | 64 × 96, true dual port (A: loader/engine R/W, B: renderer read-only) | 6 144 | 29 of 64 records |

Both cores are implemented in block RAM: 5 BRAM tiles in total (10 %). The
placed utilisation report lists one `game_rom_bmg` and one `obj_ram_bmg`
instance. A 16-entry palette and the 32 line slots are kept in registers and
LUT RAM (8 LUTs used as distributed RAM).

### 3.4 Resource cost (post-implementation, Vivado 2017.4)

| Resource | Used | Available | % |
|---|---|---|---|
| Slice LUTs | 3 285 | 20 800 | 15.79 |
| Slice registers | 2 249 | 41 600 | 5.41 |
| Block RAM tiles | 5 | 50 | 10.00 |
| DSP48 | 0 | 90 | 0 |
| Bonded IOB | 58 | 106 | 54.72 |
| BUFG | 1 | 32 | 3.13 |

Timing (`reports/timing_summary.txt`): WNS **+0.473 ns**, TNS 0, WHS
**+0.081 ns**, THS 0, 0 failing endpoints out of 6 431, on the single 100 MHz
clock `sys_clk_pin`. DRC (`reports/drc.txt`): 0 violations.

**Timing fix.** In the provided renderer, testing an object record against the
scanline and decoding the slot index happened in the same clock, which made a
path of about 12 ns. I added one pipeline stage (`p_*` registers, `sc_v3`
valid bit) to `vga_render.v`. The scan now takes one more clock but still ends
about 570 clocks before the line starts. The original file is kept in
`original_files/vga_render.v` for comparison.

### 3.5 Changeability

See Section 7: one rule change → one ROM word, zero RTL changes.

## 4. Memory Format (summary)

| Addresses | Words | Section |
|---|---|---|
| 0x000–0x003 | 4 | Directory. Word g = {valid, version=2, hdr_addr} of game g |
| 0x004–0x00D | 10 | Header: magic 0xA5, counts, section bases, arena, win score, HUD, masks, lives, wave |
| 0x00E–0x01D | 16 | Palette, 12-bit RGB |
| 0x01E–0x074 | 87 | 29 objects × 3 words (x, y, w / h, vx, vy, colour, class, owner / enable, bmode, tmode, timer, dir, marker, cooldown) |
| 0x075–0x07E | 10 | Key mappings: {op, button, trigger, owner, class, 16-bit parameter} |
| 0x07F–0x08E | 16 | 8 rules × 2 words: {event, self class, other class, owner relation} / {counter, delta, self fate, other fate, split class} |

Example: P1 ship, W0 = `038748C8` → w = 14, y = 233, x = 200. The full
bit-exact layout is in `reference_docs/MEMORY_FORMAT.md`, and every word is
decoded in `game_data/game.lst`.

## 5. RTL and Control Design

### Task 1 – `vga_timing`
A 2-bit `div` counter gives `pix_ce = (div == 3)`. `hcount` counts 0..799 and
`vcount` 0..524, advancing only on `pix_ce`. `hsync_n` is low for
656 ≤ h < 752 and `vsync_n` for 490 ≤ v < 492; both are computed from the
parameters. `frame_tick = pix_ce & h==0 & v==480`.
`scan_tick = pix_ce & h==640 & (v==524 | v<479)`, with `scan_y = v==524 ? 0 : v+1`.

### Task 2 – `button_debounce`
A two-flip-flop synchroniser `meta` feeds the logic. While `meta[1] == level`,
`cnt` is held at 0. Otherwise `cnt` counts up, and when it is all ones `level`
takes `meta[1]`. `press` pulses for one clock only on a 0→1 change of
`level`. The module works for any `CNT_BITS`.

### Task 3 – `ps2_rx` (frame receiver) — ASMD chart

```mermaid
flowchart TD
    R([rst]) --> I0["c_prev←1, nbits←0, sh←0, idle←0, code←0"]
    I0 --> S
    S["Every clock: valid←0, frame_err←0, c_prev←c_f"] --> F{c_fall?}
    F -- yes --> A["idle←0<br/>sh←{d_f, sh[9:1]}"]
    A --> N{nbits == 10?}
    N -- no --> N1["nbits←nbits+1"] --> S
    N -- yes --> C{"start==0 & stop==1<br/>& ^frame[9:1]==1 ?"}
    C -- yes --> V["code←frame[8:1]<br/>valid←1 (Moore pulse)<br/>nbits←0"] --> S
    C -- no --> E["frame_err←1<br/>nbits←0"] --> S
    F -- no --> P{nbits != 0?}
    P -- no --> S
    P -- yes --> T{"&idle?<br/>(2.6 ms)"}
    T -- no --> T1["idle←idle+1"] --> S
    T -- yes --> TE["nbits←0<br/>frame_err←1 (time-out)"] --> S
```

The `nbits` counter (0..10) is the state: 0 = idle / waiting for a start bit,
1..10 = receiving. `frame = {d_f, sh}` holds start in bit 0, data in bits 8:1,
parity in bit 9 and stop in bit 10.

### Task 4 – `kbd_state`
**4a**: an `always @*` case on `{ext, code}` with 15 accepted values. W A S D F
are accepted only without E0. The arrows (75 72 6B 74) and Enter (5A) are
accepted with or without E0. Defaults `hit=0, idx=0` prevent latches.
**4b**: only on `valid`. E0 → `ext←1`; F0 → `brk←1`; a game key →
`keys[idx] ← ~brk`; AA with no prefix → `keys←0`. Every non-prefix byte
clears `ext` and `brk`.

### Task 5 – `ge_collide`
The registered 13-bit differences are `dl = ax+aw−bx`, `dr = bx+bw−ax`,
`dt = ay+ah−by` and `db = by+bh−ay`, with one clock of latency.
`overlap` = all four > 0, so touching boxes do not overlap. The shallower axis
gives `axis_x` (a tie goes to x), and `low` tells which side of B the object A
is on.

### Task 6 – `ge_boundary`
Combinational, with all comparisons in 13-bit signed arithmetic.
- CLAMP / BOUNCE: a box that is partly out is pushed back to the edge. The
  velocity becomes 0 for CLAMP or ±|v| for BOUNCE, using `abs6`, so −32 stays −32.
- WRAP: a box that is wholly out re-enters wholly outside the opposite edge
  (`nx = xmax` or `xmin − w`).
- DESTROY: any part out sets `nen = 0`. The edge bits follow the priority
  left > right and top > bottom.

### Task 7 – `ge_split`
Position: `nx = px + ((pw − fw) >>> 1)`, an arithmetic shift, so it rounds
down even when the fragment is larger than the parent. Velocity uses 8-bit
sign-extended sums: `which=0` gives (vx−vy, vy+vx) and `which=1` gives
(vx+vy, vy−vx). Each component is saturated with `sat31` to ±31.

### Task 8 – `binary2bcd` (double dabble) — ASMD chart

```mermaid
flowchart TD
    R([rst]) --> R0["bcd1←0, bcd0←0, st←IDLE"] --> IDLE
    IDLE["IDLE<br/>done←0"] --> SQ{start?}
    SQ -- no --> IDLE
    SQ -- yes --> L["bin←in, t1←0, t0←0, n←0"] --> ADD
    ADD["ADD<br/>if t1≥5: t1←t1+3<br/>if t0≥5: t0←t0+3"] --> SHIFT
    SHIFT["SHIFT<br/>{t1,t0,bin} ← {t1,t0,bin} << 1"] --> NQ{n == 6?}
    NQ -- no --> NI["n←n+1"] --> ADD
    NQ -- yes --> N0["n←0"] --> DONE
    DONE["DONE<br/>bcd1←t1, bcd0←t0<br/>done←1"] --> IDLE
```

One conversion takes 1 + 7 × 2 + 1 = **16 clocks**, which is under the
64-clock limit. The outputs `bcd1`/`bcd0` are written only in DONE, so with
`start` tied to 1 the display never shows an intermediate value. The testbench
measured 16 clocks between `done` pulses.

### Task 9 – `hud_digits`
The region signals are top rows (dy < 4), middle rows (16 ≤ dy < 20), bottom
rows (dy ≥ 32), upper half (dy < 20), lower half (dy ≥ 16), left columns
(dx < 4) and right columns (dx ≥ 16). Segments b/f use the upper half and c/e
use the lower half. The two halves overlap on the middle bar, so the corners
are filled.

## 6. Simulation (Task 10)

All nine self-checking testbenches are in `tb/`. They are run with
`scripts/run_testbenches.tcl` (or `scripts/run_tb_xsim.ps1`) in xsim 2017.4.
Logs are in `sim_out/`.

| Testbench | Cases covered | Result |
|---|---|---|
| tb_vga_timing | 3 frames: pix_ce 1-in-4, 96-pixel hsync, 2-line vsync, active region, frame_tick at (0,480), 480 scan_ticks/frame with correct scan_y | **PASS** (3 frame_ticks) |
| tb_button_debounce | CNT_BITS = 4, bouncing press and release, long hold, short glitch ignored | **PASS** (3 press pulses) |
| tb_ps2_rx | ~12.5 kHz PS/2 timing, several codes (1D F0 E0 FF 2B), bad parity → frame_err, clock stopping mid-frame → time-out then a correct frame | **PASS** |
| tb_kbd_state | Handout worked example row by row, E0 1D ≠ W, arrows without E0, seven keys held, valid low ignored | **PASS** (37 bytes) |
| tb_ge_collide | Touching, 1-pixel overlap, x/y tie, containment, negative coordinates | **PASS** (167 cases) |
| tb_ge_boundary | Every mode × every edge, two edges at once, wholly/partly out, v = −32 | **PASS** (188 cases) |
| tb_ge_split | Both fragments, fragment larger than parent, ±31 saturation | **PASS** (100 cases) |
| tb_binary2bcd | All inputs 0..99, continuous mode never shows intermediate values | **PASS** (0..99, 16-clock period) |
| tb_hud_digits | Digits 0–9 printed as 20 × 36 text and compared with the expected patterns | **PASS** |

**[TODO]** Add waveform screenshots: a `frame_tick`/`scan_tick`, a received
PS/2 frame with `valid`, and a `ge_split` case.

## 7. Changeability Demonstration

The points for a small rock were changed from 3 to 4 (rule 2, `"delta": 3 → 4`),
and the description was compiled before and after the change
(`changeability_demo/`):

```
python3 tools/gamec.py game_data/asteroids.json            -o changeability_demo/before --name game
python3 tools/gamec.py changeability_demo/asteroids_small4.json -o changeability_demo/after --name game
diff changeability_demo/before/game.coe changeability_demo/after/game.coe
137c137
< 00123100,
---
> 00124100,
```

Exactly **one ROM word** changes: the second word of rule 2, field
`score_delta` (bits 15:12), 3 → 4. **No RTL file changes.** To show it on the
board, copy `after/game.coe` to `game_data/game.coe`, re-run
`scripts/create_game_rom_bmg.tcl` and rebuild the bitstream.
**[TODO]** Photo of the score going up by 4 for a small rock.

## 8. Bonus: Multiple Levels of Difficulty

The levels are added in the data only, with no RTL change. Three level
descriptions in `game_data/levels/` fill directory slots 1–3. Each is derived
from game 0:

| Slot | Button | Level | Changes from game 0 |
|---|---|---|---|
| 0 | btnU | Asteroids Versus (Normal) | standard game |
| 1 | btnR | Hard | large rocks 2× faster; shot cooldown 12 frames (was 8); shots live 35 frames (was 45) |
| 2 | btnD | Expert | large rocks 3× faster; 2 lives; cooldown 16; shots live 28 frames |
| 3 | btnL | Sudden Death | large rocks 3× faster; 1 life; no score target (last ship flying wins); ships move 4 px/frame |

Fragments inherit their speed from the parent through `ge_split`, so faster
large rocks also make faster medium and small rocks.

```
python3 tools/gamec.py game_data/asteroids.json game_data/levels/level1_hard.json \
    game_data/levels/level2_expert.json game_data/levels/level3_sudden.json \
    -o game_data/levels/build --name game
```

Result: 560 of 2048 ROM words used, and every slot has a worst-case update of
13 182 clocks (9.4 %). Slot 0's words in the four-slot ROM are identical to the
provided `game.coe`. Only directory words 2 and 3 differ, because they now
point to real headers. All four slots load and play through to a round end in
the reference model (`tools/gemodel.py`).

To use the levels on the board, copy `game_data/levels/build/game.coe` over
`game_data/game.coe`, re-run `scripts/create_game_rom_bmg.tcl` and rebuild.
LED 15 then stays dark for btnR/btnD/btnL, and LED 11:10 shows the loaded slot.
**[TODO]** Demo of at least two levels.

## 9. Hardware Results

- Bitstream: `vivado_proj/asteroids.runs/impl_1/top_basys3.bit`.
- Timing and utilisation: Sections 3.2–3.4; full reports in `reports/`.

### 9.1 Game on the VGA monitor

![Asteroids Versus running on the Basys 3, VGA output on a Dell monitor](images/hardware/vga_gameplay.jpg)

*Figure 9.1 – A round in progress, displayed at 640 × 480 @ 60 Hz.*

This photo shows that the main parts of the design work on real hardware:

- **Tasks 1 and 3:** the monitor locks to the picture, and both ships are
  drawn with their white facing markers. P1 (orange-red) faces east and
  P2 (light blue) faces west.
- **Tasks 8 and 9:** the score digits are drawn as seven-segment cells in each
  player's colour (P1 top-left, P2 top-right). Both scores read `00`.
- **Lives:** P1 still has its three life squares. P2 shows two, so P2 has
  already been hit and respawned once. That shows the collision rules
  (Task 5) and the life counter working.
- **Tasks 5 and 7:** besides two large rocks, two medium rocks are on screen,
  so a large rock has already split into two fragments.
- **Task 6:** the rocks and ships stay in the playfield instead of drifting
  away, because WRAP brings them back on the opposite side.
- **Renderer:** the screen shows no tearing or missing objects, so no
  scanline needed more than the 32 line slots.

### 9.2 Basys 3 board while the game runs

![Basys 3 board running the design: seven-segment scores and status LEDs](images/hardware/board_running.jpg)

*Figure 9.2 – The board during the same session. VGA and the USB keyboard are
connected at the top, and the DONE LED shows that the FPGA is configured.*

- **Seven-segment display (`sevenseg` + `binary2bcd`, Task 8):** P1's score is
  on the left two digits and P2's on the right two. They show `00` `00`, which
  matches the on-screen HUD.
- **LED 15** (update overrun / refused load) and **LED 14** (scanline
  overflow) are dark, as required during play. This confirms on the board the
  update budget (Section 3.2) and the 32-slot renderer limit.
- **LEDs 0–9** (held keys) are dark because no key was held when the photo was
  taken.

**[TODO]** Optional further captures: the end-of-round frame, the board-only
mode (SW15), and keyboard LEDs 0–9 lit while keys are held.

## 10. Conclusion

Completing the nine datapath and I/O blocks turned a generic BRAM-programmed
engine into a playable two-player Asteroids. The design meets timing with
positive slack after one added renderer pipeline stage. It uses a small part of
the device and finishes each frame's update in under a tenth of the vertical
blanking interval. Because game behaviour is data, the rule change and the
three difficulty levels were made by recompiling the ROM only.

Limitations:
- Diagonal motion is about 1.4× faster than straight motion.
- Rocks are solid squares.
- Fragment directions and wave layouts are deterministic, since there is no
  random-number generator.
- A game change needs a BMG regeneration and a rebuild, because the ROM is
  initialised at synthesis.

## References

1. EEL 5722 Final Project handout, *FINAL_PROJECT_STUDENT.pdf*.
2. Kit documentation: `reference_docs/ARCHITECTURE.md`, `MEMORY_FORMAT.md`,
   `GAME_DESCRIPTION.md`, `GAME_RULES.md`, `TUTORIAL.md`.
3. Digilent, *Basys 3 FPGA Board Reference Manual*.
4. Xilinx, *PG058 Block Memory Generator Product Guide*.
5. A. Chapweske, *The PS/2 Mouse/Keyboard Protocol*.
