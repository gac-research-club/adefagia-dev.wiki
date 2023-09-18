# Table Stats

## Range Type

### Short
Intended for close range attacks.

### Long
Intended for long-range attacks.

### Projectile
Intended for long-range attacks & can penetrate obstacles.

## Border Type

### Square 
- min(1)
- max(2) ***can only even value**.

![Frame 2a](https://github.com/gac-research-club/adefagia-dev/assets/43704863/f011fc2d-0ffb-416b-9233-f705b08681fb)

### Cross
- min(1) 
- max(1)

![Frame 2b](https://github.com/gac-research-club/adefagia-dev/assets/43704863/ad6e8dd7-7bd9-4bdf-bf0f-943ec5064dfa)

### Diamond
- min(1) 
- max(2)

![Frame 2c](https://github.com/gac-research-club/adefagia-dev/assets/43704863/f4fbd608-6bac-4b1c-87aa-eba667b84c4d)


## Stamina Classification
Stamina depends on each Robot
| Regeneration Per Round | 2  |
| ---------------------- | -- |
| Initial Stamina        | 6  |
| Max Stamina            | 21 |

## Stamina Used
There is two type of usage stamina:

## Normal
Example min(1) and max(5)

![Frame 3](https://github.com/gac-research-club/adefagia-dev/assets/43704863/ab001000-abbd-4165-8723-0898380ff426)

The energy used is equal as the distance.

## Reverse
Example min(1) and max(5)

![Frame 3 (1)](https://github.com/gac-research-club/adefagia-dev/assets/43704863/a4437958-d8aa-41ef-beb8-e3b3715d7efa)

The energy used is reverse from max to min.

## Move Classification
| Range Type | Weapon Name     | Min | Max | Border Type | Through | Stamina Used |
| ---------- | --------------- | --- | --- | -------------- |--|---------- |
| Short      | Shotgun         | 1   | 4   | Square         |No|Normal       |
| Projectile | Rocket Launcher | 1   | 2   | Diamond        |No|Normal       |
| Long       | Sniper          | 1   | 3   | Cross          |No|Normal       |

## Attack Classification
| Range Type  | Weapon Name    | Min | Max | Damage Constant | Border Type |Through| Stamina Used | Animation | Damage Output          |
| ---------- | --------------- | --- | --- | --------------- | ---------- | ----|-------- | ---------- | ----------------------- |
| Short      | Shotgun         | 1   | 2   | 7               | Square     | No|Reverse      | Gunshot    | Damage - Distance       | Farhan
| Projectile | Rocket Launcher | 3   | 8   | 3               | Diamond    | Yes|Normal       | Bomb       | Damage + (Distance : 2) | Surya
| Long       | Sniper          | 1   | 7   | 2               | Cross      | No|Normal       | Arrow Shot | Damage + Distance       | Alip

## Skill
| Range Type | Weapon Name     | Stamina Used | Spec                         | Grid Impact | Type Impact | Enumaration | Animation       |
| ---------- | --------------- | ------------ | ---------------------------- | ------------- | ----------- | ----------- | --------------- |
| Short      | Shotgun         | Constant (10)           | Movement Max x 2             | 0             | Nothing     | Movement    | Dash |
| Projectile | Rocket Launcher | Constant (10)           | Impact = Damage              | 3 x 3         | Square      | Attack      | Omni Fire Blue|
| Long       | Sniper          | Constant (10)           | Through Obstacle & (Max + 3) | 0             | Nothing     | Attack      | Fire Ball       |

## Armor Spesification
| Type      | Defense Constant | Health Point |
| --------- | ---------------- | ------------ |
| Aggresive | 2                | 30           |
| Balance   | 1                | 40           |
| Defensive | 0.7              | 50           |

## Helmet Spesification
| Type      | (+) Stat Percentage Defends (%) | Stat Percentage Health Point (%) |
| --------- | ------------------------------- | -------------------------------- |
| Aggresive | 2                               | \-0.4                            |
| Balance   | 1                               | 0                                |
| Defensive | 0                               | 0.3                              |

## Item Spesification
| Type        | Effect              | Round |
| ----------- | ------------------- | ----- |
| Buff Attack | +2 Damage Constant  | 1     | Dzawil
| Buff Armor  | +1 Defense Constant | 1     | Dzawil
| Repair      | +10 Health Point    | 1     | Dzawil

## Supporting Classification
| Name        | Effect            | Time                                            | Target | Category | min | max | Through | BorderType |
| ----------- | ----------------- | ----------------------------------------------- | ------ | -------- | --- | --- |----| ---------- |
| StunGranate | Stun              | Player 1 (current round), Player 2 (next round) | Grid   | Attack   | 1   | 8   |Yes| Diamond    |
| Smoke       | Invincible        | Player 1 (current round), Player 2 (next round) | Grid   | Defend   | 1   | 8   |Yes| Diamond    |
| Shield      | Spawning Obstacle | Player 1 (current round), Player 2 (next round) | Grid   | Defend  | 1   | 8   |Yes| Diamond    |
