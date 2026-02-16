# Translation Table

This document contains translations of all non-English content found in the character files (Korean, Japanese, Spanish). Original text is preserved for reference.

---

## 1. skill.txt (Korean, EUC-KR)

### Controls
| Original (Korean) | English |
|-------------------|---------|
| X-약펀치 | X - Light Punch |
| Y-강펀치 | Y - Strong Punch |
| Z-회피(↓Z로 날리기) | Z - Dodge (↓Z to throw) |
| A-약킥 | A - Light Kick |
| B-강킥 | B - Strong Kick |
| C-모드발동 | C - Mode Activation |

### System
| Original (Korean) | English |
|-------------------|---------|
| 회피 | Dodge |
| 회피 : → or ← + Z or X+A | Dodge: → or ← + Z or X+A |
| 날리기공격 | Throw Attack |
| 날리기공격 : Y+B or ↓Z (공중에선 Z) | Throw Attack: Y+B or ↓Z (Z in air) |
| 모드발동 | Mode Activation |
| 모드발동 : Y+A or C | Mode Activation: Y+A or C |
| 캔슬모드발동 | Cancel Mode Activation |
| 캔슬모드발동 : Y+A or C (커멘드 →로 유지로 달리기) | Cancel Mode: Y+A or C (hold → to run) |
| MAX1은 모드발동중 기하나 이상일시 사용가능 | MAX1: Usable when in mode with 1+ power |
| MAX2는 모드발동에 에너지 1/4이하이거나 모드발동중 기두개이상일시 사용가능 | MAX2: Usable when energy ≤1/4 in mode or 2+ power in mode |
| 버튼 두개이상 누르는 기술류나 모드발동은 단축키 C를 기본으로한다 | Multi-button moves/mode use C as shortcut |
| 예로 기두개이상일시 기본기 히트중 C를 누르면 캔슬(기두개소모)로 모드가 발동하고.. | e.g. With 2+ power, pressing C during basic hit cancels (costs 2) to activate mode |
| 마찬가지로 기두개이상일시 기본기 히트중 필살기커멘드 버튼을 Y+A로 쓰면 모드가 발동(기두개소모)되면서 필살기발동 | Similarly, with 2+ power, Y+A during basic hit activates mode (costs 2) and special |
| 네오웨이브의 언제든지켄슬도입으로 필살기히트중 필살기를 쓰면 기하나가소모되면서 필살기발동 | NeoWave cancel: special during special hit costs 1 power |

### Character Name
| Original (Korean) | English |
|-------------------|---------|
| 매튜어 | Mature |

### Throws
| Original (Korean) | English |
|-------------------|---------|
| 데스 블로우 | Death Blow |
| 백 러시 | Back Rush |
| (가까이) | (close) |

### Special Moves
| Original (Korean) | English |
|-------------------|---------|
| 데스 로우 | Death Row |
| 서크러리지 | Sacrifice |
| 메탈 마사커 | Metal Massacre |
| 데스페어 | Despair |
| 디 사이드 | D Side |
| 헤븐즈 게이트 | Heaven's Gate |
| 에보니 티어즈 | Ebony Tears |

### Super Moves
| Original (Korean) | English |
|-------------------|---------|
| 녹터널 라이츠 | Nocturnal Lights |
| ECSTASY 816 | ECSTASY 816 |

---

## 2. mature.cns (Korean Comments, EUC-KR)

### Variable Comments
| Original | English |
|----------|---------|
| fvar(1)=약공격 범위 | fvar(1)=Light attack range |
| fvar(2)=약공격 판정 | fvar(2)=Light attack hitbox |
| fvar(3)=강공격 범위 | fvar(3)=Strong attack range |
| fvar(4)=강공격 판정 | fvar(4)=Strong attack hitbox |
| fvar(5)=날리기공격 범위 | fvar(5)=Throw attack range |
| fvar(6)=날리기공격 판정 | fvar(6)=Throw attack hitbox |
| fvar(7)=약공격 가드경직 | fvar(7)=Light attack guard stun |
| fvar(8)=강공격 가드경직 | fvar(8)=Strong attack guard stun |
| fvar(9)=날리기공격 가드경직 | fvar(9)=Throw attack guard stun |
| fvar(10)=맞을 때 밀려나는 x좌 | fvar(10)=Hit pushback X |
| fvar(11)=맞을 때 밀려나는 y좌 | fvar(11)=Hit pushback Y |
| fvar(12)=맞는 대형 중간값 | fvar(12)=Hit recovery midpoint |
| var(1)=시작파워치료설정 | var(1)=Start power setup |
| var(2)=2k2모드 | var(2)=2k2 mode |
| var(3)=2k2모드1이상이면 모드발동중 | var(3)=2k2 mode active (when ≥1) |
| var(4)=기본잡기우선권 | var(4)=Basic throw priority |
| var(5)=실제이상의잡기필살기우선권 | var(5)=Special throw priority |
| var(6)=추가커멘드입력 | var(6)=Additional command input |
| var(7)=??? | var(7)=??? |
| var(8)=점프의 방향 | var(8)=Jump direction |
| var(9)=가드,매튜어콤보 | var(9)=Guard, Mature combo |
| var(12)=잡기테크 | var(12)=Throw tech |
| var(13)=슈퍼스타일락 | var(13)=Super move lock |
| var(16)=슈퍼스타일값은값 도움용도는찾았지만;절대절에찾아있고않음 | var(16)=Super style override |
| var(17)=절대절회복량 우 | var(17)=Absolute recovery |
| var(18)=절대절회복량 앞 | var(18)=Absolute recovery |
| var(19)=2회전이상시 실제공격절 | var(19)=2+ round attack |
| var(20)=2k2모드 기관 | var(20)=2k2 mode power |
| var(21)=2k2모드 캔슬관1 | var(21)=2k2 cancel helper 1 |
| var(22)=2k2모드 캔슬시가능관 | var(22)=2k2 cancel timing |
| var(23)=2k2모드 캔슬관2 | var(23)=2k2 cancel helper 2 |
| var(24)=기본기모드 캔슬관3 | var(24)=Basic cancel helper 3 |
| var(25)=필살기류 입력 | var(25)=Special move input |
| var(26)=기본기류 입력 | var(26)=Basic move input |
| var(27)=캔슬관 회전챗을때만 | var(27)=Cancel helper (round only) |
| var(28)=초필살기류 입력 | var(28)=Super move input |
| var(30)=점프챗을시 방향관 | var(30)=Jump attack helper |
| var(33)=절에있지만 2k2모드인가절 | var(33)=2k2 mode variant |
| var(36)=맥모드모드치료설정 | var(36)=Max mode power setup |
| var(37)=맥모드모+공격설정 | var(37)=Max mode + attack setup |
| var(38)=맥모드모드에있지만37이상이상이것이것;; | var(38)=Max mode power check |
| var(39)=맥모드실대공격 | var(39)=Max mode power drain |
| var(40)=회전실용도설정 | var(40)=State helper setup |
| var(41)=판정인가절 절 | var(41)=Guard variant |
| var(44)=이것절(권법회전회피 약강설정) | var(44)=KOF-related |
| var(48)=라운드이벤트설정 | var(48)=Round event setup |
| var(49)=2도이벤트스펙터설정 | var(49)=2-round event specter |
| var(50)=사용시 2k2모드에 가능도도 | var(50)=2k2 mode timing |
| var(51)=2도이벤트스펙터설정 | var(51)=2-round event specter |
| var(52)=도이벤트수치 | var(52)=Round count |
| var(53)=있지만않고 있으나 응용은 절이고있음 2k2 | var(53)=2k2 (unused) |
| var(55)=AI | var(55)=AI |
| var(57)=2k2모드파워치료설정? | var(57)=2k2 mode power setup |
| var(58~59)=점프.. | var(58–59)=Jump |

### State Comments
| Original | English |
|----------|---------|
| 99 점프 스타트 | 99 Jump Start |
| 100 러닝 포워드 | 100 Run Forward |
| 101 러닝 | 101 Running |
| 105 러닝 | 105 Run Back |
| 106 러닝 | 106 Run |
| 200 스탠드 라이트펀치 | 200 Stand Light Punch |
| 205 스탠드 라이트펀치 | 205 Stand Light Punch (chain) |
| 210 스탠드 스트롱펀치 | 210 Stand Strong Punch |
| 215 스탠드 스트롱펀치 | 215 Stand Strong Punch (chain) |
| 230 스탠드 라이트킥 | 230 Stand Light Kick |
| 235 스탠드 라이트킥 | 235 Stand Light Kick (chain) |
| 240 스탠드 스트롱킥 | 240 Stand Strong Kick |
| 245 스탠드 스트롱킥 | 245 Stand Strong Kick (chain) |
| 250 CD 날리기 공격 | 250 CD Throw Attack |
| 260 가드모드 CD 날리기 공격 | 260 Guard Mode CD Throw Attack |
| 400 앉아 라이트펀치 | 400 Crouch Light Punch |
| 410 앉아 스트롱펀치 | 410 Crouch Strong Punch |
| 430 앉아 라이트킥 | 430 Crouch Light Kick |
| 440 앉아 스트롱킥 | 440 Crouch Strong Kick |
| 600 공중 라이트펀치 | 600 Jump Light Punch |
| 610 공중 스트롱펀치 | 610 Jump Strong Punch |
| 630 공중 라이트킥 | 630 Jump Light Kick |
| 640 공중 스트롱킥 | 640 Jump Strong Kick |
| 650 공중 CD | 650 Jump CD |
| 700 C잡기 | 700 C Throw |
| 750 | 750 (F+B cancel) |
| 800 C잡기 | 800 C Throw |
| 810 C 잡기 성공 | 810 C Throw Success |
| 811 C잡기 실패 | 811 C Throw Fail |
| 812 P2 잡기상태 | 812 P2 Throw State |
| 820 C잡기 성공 별 | 820 C Throw Success variant |
| 830 C잡기 성공 별2 | 830 C Throw Success variant 2 |
| 850 D잡기 | 850 D Throw |
| 860 D 잡기 성공 | 860 D Throw Success |
| 870 D 잡기 실패 | 870 D Throw Fail |
| 900 앞구르기 | 900 Roll Forward |
| 910 달리면서 앞구르기 | 910 Roll Forward (from run) |
| 920 가드모드 앞구르기 | 920 Guard Mode Roll Forward |
| 930 모드 앞구르기 | 930 Mode Roll Forward |
| 950 뒤구르기 | 950 Roll Back |
| 960 가드모드 뒤구르기 | 960 Guard Mode Roll Back |
| 1000 데스로우 약 | 1000 Death Row (A) |
| 1010 데스로우 약 회전 | 1010 Death Row (A) recovery |
| 1020 데스로우 약 맞는 | 1020 Death Row (A) hit |
| 1050 데스로우 강 | 1050 Death Row (C) |
| 1100 메탈마사커 약 | 1100 Metal Massacre (A) |
| 1150 메탈마사커 강 | 1150 Metal Massacre (B) |
| 1200 데스페어 약 | 1200 Despair (A) |
| 1250 데스페어 강 | 1250 Despair (C) |
| 1300 데스로우 약 | 1300 Death Row reverse (A) |
| 1350 데스로우 강 | 1350 Death Row reverse (C) |
| 1400 서크러리지 약 | 1400 Sacrifice (A) |
| 1450 서크러리지 강 | 1450 Sacrifice (C) |
| 1500 에보니티어즈 약 | 1500 Ebony Tears (A) |
| 1550 에보니티어즈 강 | 1550 Ebony Tears (C) |
| 3000 헤븐즈게이트 약 | 3000 Heaven's Gate (A) |
| 3050 헤븐즈게이트 강 | 3050 Heaven's Gate (B) |
| 3100 녹터널라이츠 약 | 3100 Nocturnal Lights (A) |
| 3150 녹터널라이츠 강 | 3150 Nocturnal Lights (C) |
| 3200 헤븐즈게이트 MAX | 3200 Heaven's Gate MAX |
| 3300 녹터널라이츠 MAX | 3300 Nocturnal Lights MAX |
| 3400 ECSTASY 816 MAX2 | 3400 ECSTASY 816 MAX2 |
| 2k2 mode start 모드 | 2k2 mode start |
| 절게임스펙터 | Win pose specter |
| 도이벤트설정 | Round event setup |

---

## 3. mature.cmd (Korean Comments)

| Original | English |
|----------|---------|
| 입력류 기본기 | Input basic move |
| 입력류 필살기 | Input special move |
| 입력류 초필살기 | Input super move |
| 2k2모드 캔슬 | 2k2 mode cancel |
| 모드 시가능?? | Mode timing |
| 모드 시가능절절없을때 | Mode timing (when not available) |
| 2k2 mode 모드 | 2k2 mode |
| Super Motions 시작 | Super Motions start |
| standing CD 날리기 공격 | Standing CD throw attack |
| 가드모드 CD 날리기 공격 | Guard mode CD throw attack |
| 앞구르기 | Roll forward |
| 달리면서 앞구르기 | Roll forward (from run) |
| 가드모드 앞구르기 | Guard mode roll forward |
| 모드 앞구르기 | Mode roll forward |
| 뒤구르기 | Roll back |
| 가드모드 뒤구르기 | Guard mode roll back |
| 공중과정 | Air process |
| standing 근접 공격 | Standing close attack |
| 근접 약펀치 | Close light punch |
| 근접 강펀치 | Close strong punch |
| 근접 약킥 | Close light kick |
| 근접 강킥 | Close strong kick |
| standing 약펀치 | Standing light punch |
| standing 약킥 | Standing light kick |
| standing 강펀치 | Standing strong punch |
| standing 강킥 | Standing strong kick |
| 앉아 약펀치 | Crouch light punch |
| 앉아 약킥 | Crouch light kick |
| 앉아 강펀치 | Crouch strong punch |
| 앉아 강킥 | Crouch strong kick |
| 공중 약펀치 | Jump light punch |
| 공중 약킥 | Jump light kick |
| 공중 강펀치 | Jump strong punch |
| 공중 강킥 | Jump strong kick |
| C잡기 | C Throw |
| D잡기 | D Throw |
| RunFwd | Run Forward |
| RunFwd | Run Forward |
| RunB | Run Back |
| 공중공격 | Jump attack |
| 가드 | Guard |
| 초필 | Super |
| Taunt | Taunt |

---

## 4. maturea.cns

| Original | English |
|----------|---------|
| 5040변형 | 5040 variant |

---

## 5. matureb.cns (Korean Comments)

| Original | English |
|----------|---------|
| 맥초필 이벤트 | MAX super event |
| 기본기 이벤트 | Basic event |
| 라운드이벤트 스펙터 | Round event specter |
| 라운드이벤트 포함 | Round event include |

---

## 6. FutaCode.cns (Spanish Comments)

| Original (Spanish) | English |
|-------------------|---------|
| Variables: | Variables: |
| var(47) = efectos (0-no efectos; 1-transparencia; 2-transparencia/Zoom; 3-Zoom) | var(47) = effects (0=none; 1=transparency; 2=transparency/Zoom; 3=Zoom) |
| var(54) = variable para Poses | var(54) = pose variable |
| var(56) = Cuenta de venidas | var(56) = orgasm count |
| fvar(39) = Barra de minijuego - velocidades (0 a 100) | fvar(39) = Mini-game bar - speeds (0 to 100) |
| Release vic | Release victim |
| Release | Release |
| FUTA GRAB | FUTA GRAB |
| SUCCESS FUTA GRAB | SUCCESS FUTA GRAB |
| FUTA GRAB VIC | FUTA GRAB Victim |
| Futa State main | Futa State main |
| Victim State Main | Victim State Main |
| Missionary Cum | Missionary Cum |
| Missionary Vic Cum | Missionary Victim Cum |
| Doggy Cum | Doggy Cum |
| Doggy Vic Cum | Doggy Victim Cum |
| Press Cum | Press Cum |
| Press Vic Cum | Press Victim Cum |
| Busy Char | Busy Character |

---

## 7. READ ME.txt (Spanish/English - Preserved)

The READ ME.txt file contains Spanish and English instructions. Key terms:
- **Español**: Spanish section
- **English**: English section
- **Agarre**: Grab
- **Minijuego**: Mini-game
- **Agresor**: Aggressor
- **Victima**: Victim
- **Misionario**: Missionary
- **Perrito**: Doggy
- **Efectos**: Effects

---
