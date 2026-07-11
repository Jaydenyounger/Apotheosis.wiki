## AI System Components
[Burnfront's](https://jaydenyounger.itch.io/burnfront-combat-demo) AI System is being used as the scaffolding for Project Sanity's AI System. 
> [!NOTE]
> Elements/Components of Burnfront's AI System will be denoted with a (~) symbol next to them. 

```
Blackboard:
BB_EnemyCultist (partially provided by BB_DefaultEnemyBlackboard)
-SelfActor(Object) 			 (~)
-Target(Object)				 (~)
-AggressionMeter(Float 0-100)
-AggressionState(Enum)
-Observed Actor State(Enum)
-CanSeeTarget(Bool)
-CanSeeCorpse(Bool)
-Point Of Interest(Vector)	 (~)
-Attack Radius(Float)		 (~)
-Distance To Target(Float)	 (~)

Enum:
E_CultistState
-Passive
-Investigative
-Combat

E_SetMovementSpeed (~)
-Idle
-Walking
-Jogging
-Running

Systems:
PatrolRoute (~)

Tasks:
BTTask_SetMovementSpeed   (~)
BTTask_MoveToPatrolPoints (~)
BTTask_ClearFocus         (~)
BTTask_MoveToPatrolPoints (~)
BTTask_MoveToAlly
BTTask_InvestigateDisturbance
BTTask_Wait
BTTask_LookAround
BTTask_SearchArea
BTTask_ActivateSiegeMode
BTTask_ResumePatrol
BTTask_HoldPosition
BTTask_Rally
BTTask_Pressure
BTTask_Dies

Decorators:
BTD_EnemyHasPatrolRoute (~)
BTD_PlayerIsTouchingEnemy
BTD_CanSeeDeadEnemy

EQS:
EQS_Target    (~)
EQS_FindCover (~)

```

***
## General AI System Flow
The general flow of the AI System logic can be visualized with the image below:

<img width="252" height="852" alt="Project Sanity_AI System Flowchart" src="https://github.com/user-attachments/assets/ede6b80b-9707-4625-b59f-bdae744133bb" />

***

## Aggression Meter
The Aggression Meter is a system which facilitates certain decision-making for an Enemy. 
<br>Specifically, whether if the enemy will change states depending on certain external stimuli. 
<br>Said stimuli is broken down into two categories: Visual and Audio. Both categories affect an Enemy's Aggression Meter differently.

The specifics for how Visual and Audio detection work can be seen below:

## Audio Detection
<img width="834" height="1396" alt="Project Sanity_ Tiered Noise Detection" src="https://github.com/user-attachments/assets/f1172d93-4eb1-4990-a1be-c51395a3d0b8" />

<img width="1882" height="305" alt="Noise Detection_Example Scenario" src="https://github.com/user-attachments/assets/9e421794-96b9-47f9-b2ee-186c7e1749f8" />

## Visual Detection
<img width="2132" height="1411" alt="Visual Detection_ Example Scenario_Aggression Meter" src="https://github.com/user-attachments/assets/d9f773fd-97b4-400f-8af8-48b02f8e53c2" />

