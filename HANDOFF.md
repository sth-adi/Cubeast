# MoYu WCU_MY3 Smart Cube Web App — Project Handoff

You are continuing development of a single-file HTML web app (`cubedev.html`) for a **MoYu WCU_MY3 Bluetooth smart Rubik's cube**. The app connects via Web Bluetooth, tracks moves in real-time, shows a live 3D Three.js cube, times CFOP solves, and displays a post-solve analysis modal. This is a highly technical project with a deeply established codebase. Read everything below carefully before touching anything.

---

## The File

The working file is at `/mnt/user-data/outputs/cubedev.html` (~1506 lines, ~73KB). Always work from `/home/claude/cubedev.html` and copy to `/mnt/user-data/outputs/cubedev.html` when done. Use `present_files` to share it.

---

## Confirmed BLE Protocol

**Service UUID:** `0783b03e-7735-b5a0-1760-a305d2795cb0`
**Read char:** `...5cb1` | **Write char:** `...5cb2`
**Encryption:** AES-128-ECB. Key and IV are derived from the device MAC address using a proprietary derivation stored in the `KEYS` LZString constants in the file. `initKeys(mac)` handles this — do not touch.
**Init sequence on connect:** opcodes `161 → 163 → 164 → 167` (100ms pauses between each). State poll: opcode `163` every 2 seconds.

**Packet types:**
| Type | Description |
|------|-------------|
| 163 | State packet (used for solved detection only — bytes compared against reference) |
| 164 | Battery level: `dec[1]` = percentage |
| 165 | Move notification — primary data source |
| 167 | IMU enable (sent by us) |
| 171 | IMU data stream |

---

## Move Packet (Type 165) Decoding

- **Move counter:** `dec[11]` — uint8, wraps 0–255, increments by 1 per move
- **Deduplication:** `(counter - lastCounter + 256) % 256` with ring arithmetic
- **Shift register:** Packet holds last 5 moves. Position 0 (bits 96–100) = newest move
- **Multi-move recovery:** When counter jumps by N, replay N moves oldest-first
- **Face mapping:** `PROTO_FACE_NAMES = ['F','B','U','D','L','R']`; `face = value >> 1`; `direction = value & 1` (0=CW, 1=CCW/prime)

---

## State Packet (Type 163) — Solved Detection Only

The state packet encoding is proprietary and was never fully decoded. We use **byte comparison** against a known reference:

```
FACTORY_SOLVED_BYTES = [0xb4,0x24,0x2d, 0xb4,0x24,0x2d, 0x49,0x24,0x92, 0x49,0x24,0x92, 0xb4,0x5a,0x2d, 0xb4,0x5a,0x2d]
```
These are bytes 0–17 of the decrypted state packet for MAC `CF:30:16:01:DC:5A` when the cube is solved. `isSolvedByBytes(dataBytes)` compares the live packet against `solvedStateBytes` (pre-loaded from `FACTORY_SOLVED_BYTES` on connect). This is the only reliable solved detection method.

---

## Cube State Model

**54 facelets, indexed 0–53:**
```
U=0-8, D=9-17, F=18-26, B=27-35, R=36-44, L=45-53
```
**Colors:** `0=W(U), 1=Y(D), 2=G(F), 3=B(B), 4=R(R), 5=O(L)`

**Sticker positions (critical — do not alter):**
```
U(0-8):  ULB=0  UB=1  URB=2  UL=3  U=4  UR=5  ULF=6  UF=7  URF=8
D(9-17): DLF=9  DF=10 DRF=11 DL=12 D=13 DR=14 DLB=15 DB=16 DRB=17
F(18-26):ULF=18 UF=19 URF=20 FL=21 F=22 FR=23 DLF=24 DF=25 DRF=26
B(27-35):URB=27 UB=28 ULB=29 BR=30 B=31 BL=32 DRB=33 DB=34 DLB=35
R(36-44):URF=36 UR=37 URB=38 FR=39 R=40 BR=41 DRF=42 DR=43 DRB=44
L(45-53):ULB=45 UL=46 ULF=47 BL=48 L=49 FL=50 DLB=51 DL=52 DLF=53
```

**Centers are fixed:** `U=4, D=13, F=22, B=31, R=40, L=49` — never move, used as color reference.

**Verified MOVE_PERMS (all 12 moves, verified 4×=identity and directionally correct):**
```javascript
const MOVE_PERMS = {
  F:   [[18,20,26,24],[19,23,25,21],[6,36,11,53],[7,39,10,50],[8,42,9,47]],
  "F'":[[18,24,26,20],[19,21,25,23],[6,53,11,36],[7,50,10,39],[8,47,9,42]],
  B:   [[27,29,35,33],[28,32,34,30],[2,45,17,38],[1,48,16,41],[0,51,15,44]],
  "B'":[[27,33,35,29],[28,30,34,32],[2,38,17,45],[1,41,16,48],[0,44,15,51]],
  U:   [[0,2,8,6],[1,5,7,3],[18,27,36,45],[19,28,37,46],[20,29,38,47]],
  "U'":[[0,6,8,2],[1,3,7,5],[18,45,36,27],[19,46,37,28],[20,47,38,29]],
  D:   [[9,11,17,15],[10,14,16,12],[24,51,33,42],[25,52,34,43],[26,53,35,44]],
  "D'":[[9,15,17,11],[10,12,16,14],[24,42,33,51],[25,43,34,52],[26,44,35,53]],
  L:   [[45,47,53,51],[46,50,52,48],[18,0,29,9],[21,3,32,12],[24,6,35,15]],
  "L'":[[45,51,53,47],[46,48,52,50],[9,29,0,18],[12,32,3,21],[15,35,6,24]],
  R:   [[36,38,44,42],[37,41,43,39],[2,27,17,20],[5,30,14,23],[8,33,11,26]],
  "R'":[[36,42,44,38],[37,39,43,41],[2,20,17,27],[5,23,14,30],[8,26,11,33]],
};
```

---

## Three.js 3D Cube — Critical Architecture Notes

**This is the most complex and fragile part of the codebase. Read carefully.**

There are **two separate Three.js cube instances**:

### 1. Live Cube (`makeCubeScene`) — animated, drag-to-rotate
- 26 cubies built at `cx,cy,cz ∈ {-1,0,1}` (excluding centre), each with coloured sticker `PlaneGeometry` meshes
- Cube axes: `x=R(+)/L(-)`, `y=U(+)/D(-)`, `z=F(+)/B(-)`
- Animated moves: a pivot `Group` reparents the relevant slice, rotates it, then restores cubies to `cubeGroup`
- **`getFaceletIdx(cx, cy, cz, face)`** maps cubie position+face to the state array index. Uses `row=1-cz` for U face (not `cz+1`) — this is intentional: the animation physically rotates sticker meshes, so `updateColors` reads the "wrong" index which is compensated by the physical rotation. **Do not change this.**
- After each animation, `c.cx/cy/cz` are updated to the cubie's new logical position. **faceletIdx is NOT updated** — the animation handles visual correctness, not `updateColors`.
- **`updateColors(state)`** — for internal use only after resetToSolved
- **`resetToSolved(state)`** — the only safe way to hard-reset the live cube: cancels animation queue, moves all cubies back to their `initCx/initCy/initCz` positions, zeroes rotations, then calls `updateColors`. Called on connect, sync, and hardware-confirmed solved.
- **`enqueueMove(moveName)`** — queues an animated move. Each real cube move calls this.
- **Never call `updateColors` directly on the live cube from outside** — always use `resetToSolved`.

### 2. Replay Cube (`makeCubeSceneReplay`) — static, drag-to-rotate
- Same cubie construction, but no animation
- **`getFI(cx, cy, cz, face)`** uses `row=cz+1` for U face — this is the **correct** static mapping
- **`updateColors(state)`** — called directly whenever the replay step changes. Works correctly because cubies never animate, so they stay at their construction positions.
- Shown in the post-solve modal right panel

### `getFaceletIdx` for live cube (all faces):
```javascript
case 0: base=0;  row=1-cz;  col=cx+1; break; // U — animation-compensated, keep as-is
case 1: base=9;  row=1-cz;  col=cx+1; break; // D
case 2: base=18; row=1-cy;  col=cx+1; break; // F
case 3: base=27; row=1-cy;  col=1-cx; break; // B (mirrored)
case 4: base=36; row=1-cy;  col=1-cz; break; // R
case 5: base=45; row=1-cy;  col=cz+1; break; // L
```

### `getFI` for replay cube (all faces):
```javascript
case 0: base=0;  row=cz+1;  col=cx+1; break; // U — correct static mapping
case 1: base=9;  row=1-cz;  col=cx+1; break; // D
case 2: base=18; row=1-cy;  col=cx+1; break; // F
case 3: base=27; row=1-cy;  col=1-cx; break; // B
case 4: base=36; row=1-cy;  col=1-cz; break; // R
case 5: base=45; row=1-cy;  col=cz+1; break; // L
```

### `MOVE_AXIS_SLICE` (animation axis/direction/slice):
```javascript
F:  {axis:'z',dir:-1,sliceVal:1},  "F'": {axis:'z',dir:1, sliceVal:1},
B:  {axis:'z',dir:1, sliceVal:-1}, "B'": {axis:'z',dir:-1,sliceVal:-1},
U:  {axis:'y',dir:-1,sliceVal:1},  "U'": {axis:'y',dir:1, sliceVal:1},
D:  {axis:'y',dir:1, sliceVal:-1}, "D'": {axis:'y',dir:-1,sliceVal:-1},
R:  {axis:'x',dir:-1,sliceVal:1},  "R'": {axis:'x',dir:1, sliceVal:1},
L:  {axis:'x',dir:1, sliceVal:-1}, "L'": {axis:'x',dir:-1,sliceVal:-1},
```

---

## CFOP Phase Detection

Fixed-orientation detection (White top / Yellow bottom / Green front / standard):

```javascript
isCrossComplete(s):
  s[10]===1 && s[12]===1 && s[14]===1 && s[16]===1  // D-edge stickers = yellow
  && s[25]===2 && s[52]===5 && s[43]===4 && s[34]===3 // F,L,R,B adjacents

isF2LPairSolved(s, pair):  // 0=FR, 1=FL, 2=BR, 3=BL
  FR: s[11]===1&&s[26]===2&&s[42]===4 && s[23]===2&&s[39]===4
  FL: s[9]===1&&s[24]===2&&s[53]===5 && s[21]===2&&s[50]===5
  BR: s[17]===1&&s[44]===4&&s[33]===3 && s[41]===4&&s[30]===3
  BL: s[15]===1&&s[51]===5&&s[35]===3 && s[48]===5&&s[32]===3

isOLLComplete(s): all s[0..8] === 0 (U stickers are white)
isSolved(s): all s[i] === Math.floor(i/9)

getCFOPPhase(s): returns 'cross'|'f2l1'|'f2l2'|'f2l3'|'f2l4'|'oll'|'pll'|'solved'
```

---

## Timer State Machine

States: `IDLE → INSPECTION (15s countdown) → SOLVING → SOLVED`

- Space bar or Start button begins inspection from IDLE
- Any cube move during INSPECTION triggers `startSolving()` immediately
- `stopSolving()` is called when `isSolvedByBytes()` returns true in `handleState()`
- Inspection urgency: ≤5s remaining → faster blink, orange colour
- `startSolving()` resets `moveHistory` so the move log only shows solve moves
- `stopSolving()` clears `moveHistory` again after recording, so next solve starts clean
- CFOP phase label in header only shows during `TIMER.SOLVING`

---

## Solve Recording & Analysis

**`startRecording()`** — called from `startSolving()`. Sets `solveStartTs = Date.now()`, pushes `{state: cubeState snapshot, move: null, ts: 0}` as record[0].

**`recordMove(moveName)`** — called in `handleMove` loop **after** `startSolving()` and only when `timerState === TIMER.SOLVING`. Pushes `{state: new Uint8Array(cubeState), move, ts: Date.now()-solveStartTs, phase}`.

**Critical ordering in handleMove loop:**
```javascript
cubeState = applyMoveByName(cubeState, moveName);         // 1. update state
if (timerState===TIMER.INSPECTION) startSolving();         // 2. start timer (may change state to SOLVING)
if (timerState===TIMER.SOLVING) recordMove(moveName);      // 3. record (catches first move too)
liveCube.enqueueMove(moveName, null);                      // 4. animate
```

**`analyseSolve(record, totalMs)`** — scans the record forward, finding timestamps when each phase completed. Returns `{phases, f2lPairs, crossTs, f2l4Ts, ollTs, pllTs}`.

---

## Post-Solve Modal

Opens automatically ~400ms after `stopSolving()`. Shows:
- Total time + moves + TPS
- Phase bar chart (Cross/F2L/OLL/PLL) with proportional bars and individual times
- Recognition vs execution split per phase (first pause = recognition time, capped at 60% of phase)
- F2L pair breakdown (4 pairs with individual time + move count)
- Right panel: 3D replay cube (drag to rotate), prev/next/play controls, colour-coded move chips by phase

Solve history list in sidebar — click any solve to reopen its modal. Each solve stores its full `record` array.

---

## Current Status & Known Issues Being Debugged

**Working correctly:**
- BLE connect, packet decryption, move detection, deduplication
- Live 3D cube with correct colours and animated moves
- Timer, inspection countdown, scramble generator and tracker
- Post-solve modal opens with correct structure
- Session stats (last/best/ao5/ao12)
- Solve history with click-to-review
- State log / debug panel

**Currently under active debugging (as of last session):**
- **Solved detection** — `isSolvedByBytes()` should work (hardware-authoritative), but user reported the timer doesn't stop when cube is solved. Likely was caused by the now-reverted `faceletIdx` update bug breaking `resetToSolved()` → `handleState()` flow. Should be re-tested after recent fixes.
- **CFOP phase analysis** — modal shows Cross = full solve time, all other phases = 0.00. Root cause was a cascade: the bad `faceletIdx` update broke `updateColors`, and separately the recording order meant the first move wasn't captured. Both now fixed. Needs verification.
- **3D reconstruction in modal** — previously showed wrong colours. Fixed by giving the replay cube its own corrected `getFI` with `row=cz+1` for U face.

---

## What Was Just Fixed (Last Session)

1. **Reverted broken `faceletIdx` update** from animation finalise — when a cubie animated from (1,1,1) to (1,1,-1), calling `getFaceletIdx(1,1,-1, face=2)` was wrong because `face=2` (F-face) doesn't exist at `cz=-1`. This corrupted `updateColors` calls from `handleState`.
2. **Added `resetToSolved(state)`** on live cube — cancels queue, resets all cubie `position`/`rotation` to `initCx/Cy/Cz`, then calls `updateColors`. Only safe hard-reset method.
3. **Added `initCx/initCy/initCz`** stored on each cubie at construction time.
4. **Fixed first-move recording order** — `startSolving()` now called before `recordMove()` in handleMove loop.
5. **CFOP label** only visible during `TIMER.SOLVING`.
6. **Move history** cleared at `startSolving()` and `stopSolving()`.

---

## Visual Design

Cyberpunk theme, dark background `#07090d`, green accents `#00ff88`, mono font (Share Tech Mono + Bebas Neue for timers/headers). Grid layout: main column (timer + 3D canvas + move log) + 340px right sidebar (stats + scramble + history + debug). Footer shows BLE service UUID + packet count.

---

## Development Notes

- **Single HTML file** — all JS, CSS, and markup inline. No build system.
- **Three.js r128** from `cdnjs.cloudflare.com` — loaded via `<script src>`, don't change version
- **No localStorage** — all state is in-memory per session
- **AES crypto** is entirely custom (no Web Crypto API) — `AES` and `LZS` objects at top of script, do not modify
- When editing, always verify: brace balance in `<script>` section, no broken `getFaceletIdx` calls, and that `resetToSolved` is used (not `updateColors`) for all live cube hard-resets
- Run quick sanity check after edits: `python3 -c "c=open('cubedev.html').read(); s=c[c.index('<script>'):c.rindex('</script>')]; print('braces ok:', s.count('{') == s.count('}'))"`
