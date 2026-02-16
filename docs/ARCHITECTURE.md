# System Architecture Analysis

This document provides a detailed technical analysis of the Mature Futanari character's fight mode, skills, animations, and related counterpart systems.

---

## 1. File Structure Overview

| File | Purpose |
|------|---------|
| `ero_mature_futa.def` | Character definition, palette references, file links |
| `mature.cmd` | Command inputs, AI motions, state -1/-2 (command routing) |
| `mature.cns` | Main state controller (mature.cns), common states |
| `maturea.cns` | Hit states, recovery, special effects (st1) |
| `matureb.cns` | Round events, Kyo/Iori/Vice specter (st2) |
| `FutaCode.cns` | Futa grab, mini-game, positions (st3) |
| `mature.air` | Animation definitions |
| `mature.sff` | Sprite data (referenced) |
| `mature.snd` | Sound data (referenced) |

---

## 2. Fight Mode Architecture

### 2.1 Standard Mode (Normal)
- **var(3) < 1**: Standard KOF-style gameplay
- Power bar: 5000 (commented in CNS)
- Standard special/super cancel rules

### 2.2 KOF 2002 Mode (2k2 Mode)
- **var(2)**: 2k2 mode flag
- **var(3)**: When ≥ 1, enables cancel mode (기두개이상 = 2+ power stocks)
- **var(20)**: 2k2 mode power management
- **var(21), var(22), var(23), var(24)**: Cancel/BC mode helpers
- **State 1990**: 2k2 mode activation (C or A+Y when power ≥ 2000)
- **State 1991**: 2k2 mode start transition

### 2.3 Variable Reference (mature.cns)
| Variable | Purpose |
|----------|---------|
| var(1) | Round start power setup |
| var(2) | 2k2 mode flag |
| var(3) | 2k2 mode cancel (BC) flag |
| var(4) | Basic throw priority |
| var(5) | Special throw priority |
| var(6) | Additional command input |
| var(7) | Unknown |
| var(8) | Jump direction |
| var(9) | Guard, Mature combo |
| var(12) | Throw tech |
| var(13) | Super move lock |
| var(16) | Super move override |
| var(20) | 2k2 mode power |
| var(21) | 2k2 cancel helper 1 |
| var(22) | 2k2 cancel timing |
| var(23) | 2k2 cancel helper 2 |
| var(24) | Basic cancel helper 3 |
| var(25) | Special move input |
| var(26) | Basic move input |
| var(27) | Cancel timing only |
| var(28) | Super move input |
| var(30) | Jump attack helper |
| var(33) | 2k2 mode variant |
| var(36) | Max mode power setup |
| var(37) | Max mode + attack setup |
| var(38) | Max mode power check |
| var(39) | Max mode power drain |
| var(40) | State helper setup |
| var(41) | Guard variant |
| var(44) | Unknown (KOF-related) |
| var(47) | Futa grab cooldown |
| var(48) | Round event setup |
| var(49) | 2-round event specter |
| var(50) | 2k2 mode timing |
| var(51) | 2k2 mode cancel |
| var(52) | Round count |
| var(53) | 2k2 mode (unused) |
| var(55) | AI control |
| var(57) | 2k2 mode power setup |
| var(58–59) | Jump AI |

---

## 3. Skills and State Mapping

### 3.1 Basic Moves (Standing)
| State | Name | Command | Var |
|-------|------|---------|-----|
| 200 | Stand Light Punch | x | 206 |
| 205 | Stand Light Punch (chain) | x (chain) | 206 |
| 210 | Stand Strong Punch | a | 236 |
| 215 | Stand Strong Punch (chain) | a (chain) | 236 |
| 230 | Stand Light Kick | y | 216 |
| 235 | Stand Light Kick (chain) | y (chain) | 216 |
| 240 | Stand Strong Kick | b | 246 |
| 245 | Stand Strong Kick (chain) | b (chain) | 246 |

### 3.2 Crouching Moves
| State | Name | Command |
|-------|------|---------|
| 400 | Crouch Light Punch | D + x |
| 410 | Crouch Strong Punch | D + a |
| 430 | Crouch Light Kick | D + y |
| 440 | Crouch Strong Kick | D + b |

### 3.3 Jumping Moves
| State | Name | Command |
|-------|------|---------|
| 600 | Jump Light Punch | Air x |
| 610 | Jump Strong Punch | Air a |
| 630 | Jump Light Kick | Air y |
| 640 | Jump Strong Kick | Air b |
| 650 | Jump CD | Air CD |

### 3.4 Throws
| State | Name | Command | Notes |
|-------|------|---------|-------|
| 800 | C Throw (Death Blow) | →/← + Y (close) | Kung Fu Throw |
| 810–812 | C Throw hit/whiff | — | P2 state handling |
| 820–830 | C Throw variant | — | — |
| 850 | D Throw (Back Rush) | →/← + B (close) | Kung Fu Throw |
| 860–876 | D Throw hit/whiff | — | — |

### 3.5 Special Moves (Command Inputs)
| State | Name | Command | Var |
|-------|------|---------|-----|
| 1000 | Death Row (A) | D, DF, F, D, DF, F + x | 1006 |
| 1050 | Death Row (C) | D, DF, F, D, DF, F + y | 1056 |
| 1100 | Metal Massacre (A) | D, DB, B + a | 1106 |
| 1150 | Metal Massacre (B) | D, DB, B + b | 1156 |
| 1200 | Despair (A) | D, DF, F + x | 1206 |
| 1250 | Despair (C) | D, DF, F + y | 1256 |
| 1300 | Death Row reverse (A) | D, DB, B + x | 1306 |
| 1350 | Death Row reverse (C) | D, DB, B + y | 1356 |
| 1400 | Sacrifice (A) | F, D, F + x | 1406 |
| 1450 | Sacrifice (C) | F, D, F + y | 1456 |
| 1500 | Ebony Tears (A) | D, DF, F, D, B + x | 1506 |
| 1550 | Ebony Tears (C) | D, DF, F, D, B + y | 1556 |

### 3.6 Super Moves
| State | Name | Command | Var |
|-------|------|---------|-----|
| 250 | Standing CD | CD / hold D + CD | 256 |
| 260 | 2k2 Mode CD | CD (in 2k2 mode) | — |
| 3000 | Heaven's Gate (A) | D, DB, B, D, F + a | 3006 |
| 3050 | Heaven's Gate (B) | D, DB, B, D, F + b | 3056 |
| 3100 | Nocturnal Lights (A) | D, DF, F, D, DF, F + x | 3106 |
| 3150 | Nocturnal Lights (C) | D, DF, F, D, DF, F + y | 3156 |
| 3200 | Heaven's Gate MAX | D, DB, B, D, F + A+B/C | 3206 |
| 3300 | Nocturnal Lights MAX | D, DF, F, D, DF, F + X+Y/C | 3306 |
| 3400 | ECSTASY 816 (MAX2) | F, B, Y, A, F | 3406 |

### 3.7 Futa Grab System (FutaCode.cns)
| State | Name | Description |
|-------|------|-------------|
| 50000 | Futa Grab | Grab attempt (B, F, b) |
| 50001 | Success Futa Grab | Grab hit, transition to mini-game |
| 50002 | Futa Grab Victim | Victim state |
| 51000 | Futa State Main | Main futa state |
| 51010 | Missionary Cum | Missionary position climax |
| 51011 | Missionary Vic Cum | Victim climax (Missionary) |
| 51030 | Doggy Cum | Doggy position climax |
| 51031 | Doggy Vic Cum | Victim climax (Doggy) |
| 51040 | Press Cum | Press position climax |
| 51041 | Press Vic Cum | Victim climax (Press) |
| 52000 | Victim State Main | Victim main state |
| 60000 | Release | Release victim |
| 89112 | Release Vic | Victim release (air) |

---

## 4. Animation and Counterparty Mapping

### 4.1 Hit/Recovery States (maturea.cns)
| State | Type | Description |
|-------|------|-------------|
| 4277 | C | Crouch hit (HIT_LIGHT to HIT_HARD) |
| 4278 | C | Crouch hit slide (HITC_SLIDE) |
| 4330 | S | Stand hit |
| 4276 | S | Stand hit recovery |
| 4335 | A | Air hit |
| 5040 | — | HITA_RECOV (air recovery) |
| 4045 | — | KO/death |
| 4046 | — | Death continuation |

### 4.2 Round Event States (matureb.cns)
| State | Description |
|-------|-------------|
| 5600 | Round start (MAX super variant) |
| 5650 | Round start (basic variant) |
| 5610 | Round event specter (Kyo/Iori/Vice) |

### 4.3 Win/Intro States
| State | Description |
|-------|-------------|
| 3600 | Win pose helper |
| 3601 | Win pose (cancel) |
| 3605–3606 | MAX super win pose |
| 181–184 | Win pose 1–4 (Bow) |
| 191 | Introduction |
| 192 | Intro vs. screen |
| 193 | Round 2 intro |
| 195 | Taunt |

### 4.4 Movement States
| State | Description |
|-------|-------------|
| 40 | Jump start |
| 50 | Jump up |
| 100 | Run forward |
| 105 | Run back |
| 106 | Walk forward |
| 2041 | Short jump |
| 2045 | Long jump |

### 4.5 Cancel/BC States
| State | Description |
|-------|-------------|
| 700 | F+B (Sacrifice cancel) |
| 750 | F+B (2k2 cancel) |
| 900 | Roll forward |
| 910 | Roll forward (from run) |
| 920 | 2k2 mode roll |
| 930 | Mode cancel (2k2) |
| 950 | Roll back |
| 960 | 2k2 mode roll back |

---

## 5. Animation Action Mapping (mature.air)

### 5.1 Futa Grab Actions
| Action | Description |
|--------|-------------|
| 60001 | Futa Grab attempt |
| 53300 | Success Futa Grab |
| 53301 | Grab Futa Victim |

### 5.2 Position Animations
| Action | Description |
|--------|-------------|
| 70000–70004 | Missionary (Vel 1–4, Cum) |
| 71000–71003 | Missionary Victim (Vel 1–3) |
| (Doggy/Press) | Similar structure for other positions |

### 5.3 Sprite References
- **13980**: Missionary position sprites
- **12250**: Victim sprites
- **184, 21111**: Transition sprites
- **5012, 5032, 5042, 5040**: Victim grab sprites

---

## 6. Counterparty and Helper Systems

### 6.1 Futa Mini-Game Variables (FutaCode.cns)
| Variable | Purpose |
|----------|---------|
| var(47) | Effects (0=none, 1=transparency, 2=transparency+Zoom, 3=Zoom) |
| var(54) | Pose selection |
| var(56) | Orgasm count |
| fvar(39) | Mini-game bar speed (0–100) |

### 6.2 Helper IDs
| ID | Purpose |
|----|---------|
| 50157 | Impregnation check |
| 50159 | Busy character flag |

### 6.3 Round Event Specter (State 5610)
- **var(48) = 1**: vs. Kyo Kusanagi
- **var(48) = 2**: vs. Iori Yagami
- **var(48) = 3**: vs. Vice
- **var(48) = 4**: Custom opponent

---

## 7. Command Input Summary

### 7.1 Futa Grab
- **B, F, b** (← → B)

### 7.2 Special Move Commands (mature.cmd)
- Death Row: `~D, DF, F, D, DF, F, x` or `y`
- Metal Massacre: `~D, DB, B, a` or `b`
- Despair: `~D, DF, F, x` or `y`
- Sacrifice: `~F, D, $F, x` or `y`
- Ebony Tears: `~D, DF, F, $D, B, x` or `y`
- Heaven's Gate: `~D, DB, B, $D, F, a` or `b`
- Nocturnal Lights: `~D, DF, F, D, DF, F, x+y` or `c`
- ECSTASY 816: `~F, b, y, a, F`

---

## 8. AI System (mature.cmd Statedef -2)

- **AI1–AI35**: Predefined command sequences for CPU behavior
- **var(55)**: AI active flag
- AI triggers: jump, run, roll, specials, supers, throws, taunt based on distance and opponent state

---
