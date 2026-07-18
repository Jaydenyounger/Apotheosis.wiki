# Melee Enemy

Name: Heavy Cultsman

Function:
- Standard Melee Enemy
- Engages player from close range
- Patrols pre-assigned patrol paths

## Components
| Component |      Purpose      |
| --------- | ----------------- |
| Character | UE Character Class|
| AI Perception | Detects player, sounds, dead enemies|
| AI Controller | Controls decision making |
| Blackboard | Stores AI Memory |
| Behavior Tree | Choose Behaviors |
| EQS | Finds cover, Queries where player is |
| Health Component | Handles Damage Taken |
| Melee Component | Handles melee attack logic |

## Blackboard Variables
| Key | Type | Purpose |
|-----|-----|----------|
| SelfActor | Object | Represents self as an object |
| Target | Object | Current Enemy Target |
| AggressionMeter | Float (0-100) | Current Aggression Value |
| AggressionState | Enum | Denotes current aggression state (Passive, Investigate, Combat)|
| Observed Actor State | Enum | Denotes an observed ally's aggression state |
| CanSeeTarget | Bool | Denotes if target is seen or not |
| CanSeeCorpse | Bool | Denotes if a dead ally is seen or not |
| Point Of Interest | Vector | Position for actor to navigate towards |
| Attack Radius | Float | Actor's Attack Radius |
| Distance To Target | Float | Actor's distance to the target |

## Melee Attack

<img width="383" height="429" alt="Project Sanity_ Melee Attack Logic" src="https://github.com/user-attachments/assets/d583bb01-4bc4-4377-90d4-ac312923ae78" />

***
# Ranged Enemy
Name Range Cultsman

Function:
- Standard Ranged Enemy
- Engages player from medium to long range
- Patrols pre-assigned patrol areas

## Components
| Component |      Purpose      |
| --------- | ----------------- |
| Character | UE Character Class|
| AI Perception | Detects player, sounds, dead enemies|
| AI Controller | Controls decision making |
| Blackboard | Stores AI Memory |
| Behavior Tree | Choose Behaviors |
| EQS | Finds cover, Queries where player is |
| Health Component | Handles Damage Taken |
| Range Component | Handles ranged attack logic |

## Blackboard Variables
| Key | Type | Purpose |
|-----|-----|----------|
| SelfActor | Object | Represents self as an object |
| Target | Object | Current Enemy Target |
| AggressionMeter | Float (0-100) | Current Aggression Value |
| AggressionState | Enum | Denotes current aggression state (Passive, Investigate, Combat)|
| Observed Actor State | Enum | Denotes an observed ally's aggression state |
| CanSeeTarget | Bool | Denotes if target is seen or not |
| CanSeeCorpse | Bool | Denotes if a dead ally is seen or not |
| Point Of Interest | Vector | Position for actor to navigate towards |
| Attack Radius | Float | Actor's Attack Radius |
| Distance To Target | Float | Actor's distance to the target |

## Range Attack

<img width="401" height="359" alt="Project Sanity_ Range Attack Logic" src="https://github.com/user-attachments/assets/8be6df64-fa28-4187-8fba-bc941eaba691" />


## Siege Mode
Siege Mode is a Range Enemy exclusive behavior which activates upon a certain set of conditions being met.

<img width="570" height="498" alt="Project Sanity_ Siege Mode" src="https://github.com/user-attachments/assets/8d037606-08b6-436c-9536-ba0cb869f194" />

***
# General Behavior Visual

<img width="745" height="854" alt="EnemyAI_Flowchart" src="https://github.com/user-attachments/assets/41b98e2b-7631-4a3c-acbe-a02ebac102df" />

***
# Bosses

## The Cult Leader

Function: 
- Avoids close melee combat, teleports away when Player gets too close
- Raises and lowers arena platforms/pillars, creating points for the Player to ricochet shield from
- Utilizes long range attacks against the player
- 3 Phase attack patterns based on how much health it has

### Components
| Component |      Purpose      |
| --------- | ----------------- |
| Character | UE Character Class|
| AI Perception | Detects player, sounds, dead enemies|
| AI Controller | Controls decision making |
| Blackboard | Stores AI Memory |
| Behavior Tree | Choose Behaviors |
| EQS | Finds next teleport location, Queries where player is |
| Health Component | Handles Damage Taken |
| Range Component | Handles ranged attack logic |
| Teleport Component | Handles teleportation logic |

### Blackboard Variables
| Key | Type | Purpose |
|-----|-----|----------|
| SelfActor | Object | Represents self as an object |
| Target | Object | Current Enemy Target |
| CanSeeTarget | Bool | Denotes if target is seen or not |
| Tele-Point Of Interest | Vector | Position for actor to teleport at |
| Attack Radius | Float | Actor's Attack Radius |
| Distance To Target | Float | Actor's distance to the target |
| VantagePointsList | Object | List of vantage points to teleport to |

### Boss Specific Tasks & Blueprints
```
Tasks:
BTTask_TeleportToVantagePoint
BTTask_ResetPillarsPlatforms
BTTask_RaisePillarsPlatforms

BPs:
BP_VectorListWrapper
```
### Cult Leader Phases I, II, III Visual
The Cult Leader has 3 behavioral phases, starting at Phase I. 
<br>Upon receiving a certain amount of damage, the boss will transition to the next phase.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ee013277-bbc1-4e50-b04d-85bff193e2bb"
       alt="Project Sanity - Cult Leader AI Logic"
       width="1000">
</p>


***
## The Perfect Host

Function:
- Final boss, culmination of all the player has learned.
- Raises and lowers arena platforms/pillars, creating points for the Player to ricochet shield from
- Utilizes both long and close range attacks against the player
- 3 Phase attack patterns based on how much health it has
- In between each phase, summons enemies

### Components
| Component |      Purpose      |
| --------- | ----------------- |
| Character | UE Character Class|
| AI Perception | Detects player, sounds, dead enemies|
| AI Controller | Controls decision making |
| Blackboard | Stores AI Memory |
| Behavior Tree | Choose Behaviors |
| EQS | Finds next teleport location, Queries where player is |
| Health Component | Handles Damage Taken |
| Range Component | Handles ranged attack logic |
| Melee Component | Handles melee attack logic |
| Shield Charge Component | Handles shield charge logic | 
| Teleport Component | Handles teleportation logic |

### Blackboard Variables
| Key | Type | Purpose |
|-----|-----|----------|
| SelfActor | Object | Represents self as an object |
| Target | Object | Current Enemy Target |
| CanSeeTarget | Bool | Denotes if target is seen or not |
| Tele-Point Of Interest | Vector | Position for actor to teleport at |
| Attack Radius | Float | Actor's Attack Radius |
| Distance To Target | Float | Actor's distance to the target |
| VantagePointsList | Object | List of vantage points to teleport to |
| Shield Charge Cooldown | Float | Cooldown time of shield charge move |

### Boss Specific Tasks & Blueprints
```
Tasks:
BTTask_TeleportToVantagePoint
BTTask_TeleportAway
BTTask_ResetPillarsPlatforms
BTTask_RaisePillarsPlatforms
BTTask_SummonEnemies
BTTask_ShieldChargeAttack

BPs:
BP_VectorListWrapper
```

### The Perfect Host Phases I, II, III Visual
The Perfect Host has 3 behavioral phases, starting at phase I.
<br>Upon receiving a certain amount of damage, the boss will transition to the next phase.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d436c47b-4db1-4cf8-b05c-943156774cf7"
       alt="Project Sanity - The Perfect Host AI Logic"
       width="2000">
</p>

***
## The Cult General

Function:
- Big Brute w/ 2 gatling guns, relatively slow
- Boss AI is less about complexity and more about emphasizing the environment itself (i.e. destruction, arena format)
- Weak point on its back, takes reduced damage when hit from front
- 1 Health Bar, No Phases
- Heavy Melee when Player is too close, drains stamina and knocks back Player


### Components
| Component |      Purpose      |
| --------- | ----------------- |
| Character | UE Character Class|
| AI Perception | Detects player, sounds, dead enemies|
| AI Controller | Controls decision making |
| Blackboard | Stores AI Memory |
| Behavior Tree | Choose Behaviors |
| EQS | Queries where player is |
| Health Component | Handles Damage Taken |
| Range Component | Handles ranged attack logic |

### Blackboard Variables
| Key | Type | Purpose |
|-----|-----|----------|
| SelfActor | Object | Represents self as an object |
| Target | Object | Current Enemy Target |
| CanSeeTarget | Bool | Denotes if target is seen or not |
| Attack Radius | Float | Actor's Attack Radius |
| Distance To Target | Float | Actor's distance to the target |

### The Cult General AI Logic Visual
<p align="center">
  <img src="https://github.com/user-attachments/assets/f534dad2-0304-44f9-a891-1d6386163d21"
       alt="Project Sanity - The Perfect Host AI Logic"
       width="501">
</p>