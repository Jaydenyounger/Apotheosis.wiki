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


---