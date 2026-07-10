# Gameplay Overview

The player takes on the role of an unnamed private investigator drawn into a case in the central district of the city after a string of unexplained disappearances becomes tied to a single hotel. 

What initially appears to be a routine investigation quickly reveals something far more disturbing beneath the surface: a hotel overrun by cultists devoted to the worship of an AI of unknown origin, whose ultimate goal is to merge a human with their artificial god.

Behind the polished exterior of a once-thriving luxury hotel, the cult conducts horrifying experiments hidden from the public eye. Deep within the hotel’s restricted floors and sealed maintenance areas, unwilling victims are subjected to brutal procedures designed to fuse human consciousness with the cult’s artificial deity. Many of these experiments end in catastrophic failure, leaving behind unstable hosts whose bodies and minds have been permanently destroyed by the attempted integration.

The player is thrust directly into the center of a growing crisis and becomes trapped within the hotel with no clear path of escape. Underprepared and isolated from the outside world, they possess only limited defensive equipment: a compact shield that can be thrown and bounced around and a custom-built stun gun intended more for defense than outright combat. 

Survival depends on adaptability, observation, and resourcefulness. Players must carefully investigate their surroundings, uncover hidden clues, and overcome increasingly dangerous threats while slowly piecing together the truth buried beneath the hotel. Through environmental storytelling, scattered documents, and disturbing remnants of failed experiments, the player gradually connects the dots behind the disappearances, the cult’s true intentions, and the horrifying purpose of the AI they worship 

---

# Our design pillars

<img width="781" height="461" alt="Pillars of design" src="https://github.com/user-attachments/assets/95f6fd5f-8b0e-44bc-a7e1-0d427503abee" />

### The shield at the center of gameplay
The shield at the center of gameplay: The shield is the core of the player’s experience, serving as both weapon and defense. Every system is built around mastering its mechanics, from precise throws and rebounds to timing, positioning, and momentum.

### Playing as an investigator (Exploration and discovery)
Playing as an investigator: The player is not just a fighter, but an investigator. Progression is driven by exploration, observation, and uncovering hidden truths within the environment, rather than direct exposition.

### Lovecraftian horror undertones in the Cyberpunk-like future
Lovecraftian horror undertones in the Cyberpunk-like future: A cyberpunk-inspired world layered with Lovecraftian horror. Advanced technology and incomprehensible forces intertwine, creating a setting where the line between machine, mind, and something far beyond begins to collapse.

---

# Game genre

<p align="center">
  <img 
    src="https://github.com/user-attachments/assets/8179037c-6d16-4973-854d-ecd8bb8eda1d" 
    alt="Game Genre Screenshot"
    width="100%"
  />
</p>

A first-person action-adventure experience inspired by Dishonored and BioShock, where players wield a versatile rebounding shield alongside a ranged weapon to create fluid, reactive combat encounters. The gameplay emphasizes momentum, positioning, timing, and meaningful interaction with the environment, encouraging players to think tactically rather than relying solely on brute force.

Drawing heavily from Dishonored’s philosophy of player agency and systemic design, the experience is built around providing multiple solutions to encounters and exploration challenges. Players can choose to aggressively push forward through combat encounters, move cautiously using stealth and environmental awareness, or dynamically blend both playstyles depending on the situation.

At its core, the game is designed around player expression. Whether players prefer mastering shield ricochets, carefully controlling enemy positioning, exploiting environmental hazards, or balancing stealth with confrontation, the systems are intended to support a wide range of approaches without forcing a singular playstyle.

Dishonored Gameplay: https://youtu.be/366P5JjdO0g?si=E4T4IFlRhkQjmyVS


---

# Gameplay principles

> **The Shield:** The rebounding shield is the core identity of the game and the primary focus of combat design. Its mechanics, throwing, ricocheting, timing, trajectory control, and environmental interaction should remain central to both gameplay and system development.

> **Supporting Systems:** Enemy AI, level layouts, traversal mechanics, upgrades, and environmental systems should all reinforce and elevate shield-based gameplay. Every major gameplay system should contribute toward making shield interactions more meaningful and dynamic.

> **Player Agency:** Encounters should support multiple approaches, allowing players to combine combat, stealth, positioning, environmental manipulation, and ability usage to solve situations in their own way.

> **Investigation:** The player’s role as an investigator should remain central to progression. Exploration, clue gathering, environmental storytelling, and observation should drive both narrative discovery and gameplay progression.

> **Environmental Interaction:** The environment should actively participate in gameplay through destructible elements, ricochet surfaces, hazards, hidden pathways, and systemic interactions that reward experimentation.

---

# Game flow

<img width="844" height="851" alt="Game Flow Chart" src="https://github.com/user-attachments/assets/39c9b3e4-8697-40bb-b0f0-11affdaf0809" />

---

# Gameloop

Overall, the core gameplay loop consists of:

> * Exploring and navigating interconnected areas

> * Investigating clues and uncovering hidden information, and the failed hosts

> * Surviving encounters against cultists

> * Collecting Fragments from failed hoasts to gain new abilities

> * Piecing together the truth behind the hotel and its experiments

> * Progressing to stop the cult from assimilating the AI with a compatible host.

---

# Featured Mechanics

## Shield

The shield is the player's primary defensive and utility tool, designed around precision, timing, and environmental interaction.

### Core Mechanics

- Shield Throw
- Shield Block
- Shield Deflect
- Shield Push
- Shield Ricochet
- Shield Recall



## Stun Gun

The stun gun provides ranged support, allowing the player to disable enemies and complement the shield-based combat system.

### Core Mechanics

- Fire
- Reload
- Stun
- Charge Shot
- Bullet Ricochet
- Cooldown



## Player Movement

The movement system focuses on fluid traversal while supporting both exploration and combat.

### Core Mechanics

- Walking
- Sprinting
- Jumping
- Crouching
- Fall Damage



## Player States

The player's condition is communicated through gameplay and visual feedback.

### States

- Healthy
- Low Health



## Vigor System

The Vigor System manages the player's survivability and core resources.

### Attributes

- Health
- Armour
- Stamina
- Death



## Investigation System

As a private investigator, the player gathers evidence and pieces together the mystery through exploration.

### Core Mechanics

- Collect and View Logs
- Collect and View Audio Recordings
- Interact with Objects
- Mark Clues and Points of Interest
- Create and Review Personal Notes



## Fragments / Upgrades

Throughout the game, the player acquires **Fragments** from the Failed Experiments. These cybernetic upgrades grant new abilities while increasing the player's **Cyberware Threshold**. Excessive augmentation may result in **Cyberpsychosis**, encouraging players to balance power against risk carefully.

### Cyberware Threshold

- Cyberware / Upgrade Threshold Meter
- Cyber Psychosis

### Focus Enhancement (Failed Experiment 2050)

Manipulates the player's perception of time.

- Time Slowdown
- Speed Enhancement

### Gravite (Failed Experiment 2217)

Provides gravity-based combat and mobility abilities.

- Launch to Shield
- Bash
- Mark

### Visibility Mask (Failed Experiment 2319)

Grants stealth-oriented enhancements.

- Temporary Invisibility
- Enhanced Stealth



## Stealth

Although combat is a core part of the experience, players are not required to engage every enemy they encounter. The stealth system provides an alternative approach, rewarding patience, observation, and careful planning. Rather than making the player invisible or overpowered, stealth emphasizes positioning, timing, and environmental awareness.

### Core Mechanics

- Enemy line-of-sight detection.
- Crouch movement to reduce visibility and noise.
- Break the line of sight to escape enemy pursuit.
- Hide behind environmental cover.
- Distract enemies using the environment.
- Silent takedowns (where applicable).
- Reposition during combat to regain the element of surprise.



## Enviroment Interactions

The player can interact with various objects to progress through the environment, elevate combat, and add an extra bit of life in the game. 

### Core Mechanics
- Open and close doors.
- Operate switches, buttons, and control panels.
- Collect key items and objectives.
- Move or manipulate environmental objects where appropriate.
- Trigger interactive objects during combat.
- Break items and structures
- Break Items like maybe a fire extinguish exhaust system, to create a mask to hide in.
- Manipulate the environment to create tactical advantages.



## Exploration

Careful observation rewards the player with additional story content and optional discoveries.

- Locate hidden paths and shortcuts.
- Find secret rooms and failed experiments.
- Discover environmental storytelling.
- Mark important locations using the investigation system.

---

# Vigor System

### Health
<img width="321" height="361" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/d9dc2743-51c8-4c50-bd65-a33e6414cdce" />

Certain actors, enemies, and the player possess a limited resource known as HP (Health Points), which determines their current physical state and survivability within the game world. The Health System acts as a core gameplay mechanic responsible for handling damage, healing, death states, combat feedback, and survivability interactions across all applicable entities.

Whenever an entity takes damage, its HP is reduced based on incoming attacks, environmental hazards, or scripted gameplay events. Damage feedback is intended to feel impactful through animation reactions, visual effects, sound design, and gameplay responses that reinforce the intensity of combat encounters.

When an entity’s HP reaches zero, the actor enters a death state. Enemy deaths may trigger unique animations, ragdoll behavior, AI shutdowns, scripted events, or Fragment releases depending on the enemy type. Player death may result in checkpoint resets.

<img width="452" height="682" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/6ced8417-b37b-4ee2-9c4a-1fa0ff26d798" />


### Armour

<p align="center">
  <img src="https://github.com/user-attachments/assets/ffbbba13-0a7b-465e-bada-70de06862906"
       alt="Armour System"
       width="280">
</p>

Armour acts as the player's first layer of defense, absorbing incoming damage before Health is affected. This additional protective layer increases the player's survivability and delays the transition into low-health states, allowing players to remain effective in combat for longer periods.

Unlike Health, Armour is intended to be a temporary resource that players must actively manage throughout encounters. Taking unnecessary damage will quickly deplete Armour, forcing players to rely on positioning, shield usage, and exploration to preserve or replenish their defenses.


### Stamina

Stamina is a meter that dictates the amount of actions that the player can do and how long they can do it for. All of the following abilites are tied to the Stamina meter.
- Shield charge - caps the max amount of charges that the player can bounce off he shield.
- Sprinting - Stamina constantly subtracts over a period of time while the player sprints. 
- Jumping - Requires any amount of stamina to use but if the amount is 0, the player can not jump.
- Landing from a high jump - Depending on the height, when the player jumps from a high height where they can take damage, the player will take a small bump in stamina.

Stamina does recover after some time after Stamina is lost.


### Death

When the player Health hits 0 the player or whoever owns their own health system. When death does occur the following sequence will happen.
1.) quick a subtle Sound queue
2.) Health bar UI breaking and being removed
3.) Death animation
4.) once the animation is done play, the player or thing will be offically marked as dead and after some time the body will be removed.

---

# The Shield

## How it works
<img width="762" height="362" alt="Shield Overview" src="https://github.com/user-attachments/assets/a92ce5d2-1ca2-442e-9812-e74b8cf03268" />
<img width="522" height="282" alt="Untitled Diagram (3)" src="https://github.com/user-attachments/assets/b9e0d277-301a-477c-81d0-2bff2455a6f0" />

Players can throw the shield to ricochet between enemies and surfaces, creating dynamic combat chains that reward positioning, timing, and environmental awareness. The shield can also be recalled at any moment, allowing players to redirect its path, interrupt enemies, or create layered offensive opportunities during encounters.



---

# The Pistol

The player will be armed with a pistol-like weapon that does not deal much damage but has a powerful effect that spreads and can temporarily stagger enemies, giving time for the player to line up shots. 

---




