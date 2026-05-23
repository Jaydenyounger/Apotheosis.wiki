# Base Enemies

## Heavy Cultsman
- Main method of attack: Melee

## Range Cultsman
- Main method of attack: Range

---

# General Behaviors and Systems

## Combat State: Directly fighting against the player
- Attacking.
- Taking Cover (taking cover using what, not sure).
- Ranged Enemies: Siege Mode (hold down position, in certain scenarios such as narrow corridors/hallways); If not in siege mode and not actively attacking player, converge close to player’s location such that ranged attacks can hit.
- Melee Enemies: Converge on player’s location, attack when within melee range of the player.
- If they see another enemy in a combat state and see the player, go into combat state.
- If they see an enemy die, go into combat state.
- If they see the player (so much that it’s glaringly obvious) they enter the combat state.

## Investigate State: Looking for the player
- Moves towards and checks area where the disturbance was made.
- Checks other rooms in the immediate area if the player hasn’t been found.
- Can be activated upon seeing an enemy’s body.
- Can be activated if they see another enemy in the investigate state.
- If player bumps into an enemy outside their line of sight, enemy goes into investigative state.
- If they see another enemy in a combat state and don’t see the player, go into investigate state.
- If they see an enemy’s body, go into investigate state if player’s current location is unknown.

## Passive State: Not looking for or fighting the player
- Either not-moving or in a designated patrol route.
- Loops through the patrol route predictably.
- If they see another enemy in an investigate state, then switch from passive to investigate.

## Aggression Meter
- When the player is in sight of the enemy, a meter will progress through three states: Clear, Orange, and Red. 
  - Clear = Passive state
  - Orange = Investigate state
  - Red = Combat state
- When the enemy is in the Investigate state, it is a lot easier to pick up on the player and enter the combat state. Either reduce the max PT needed or increase the PT given when the player is seen while the enemy is in the Investigate state.

## Communicating with other enemies 
- When an enemy spots the player.
  - Large distant field goes off.
    - Enemies in this field instantly go into their Investigate state and group up around the point of interest.
    - If the player is seen, they will enter their combat state. 

## Navigation
- Jumping to different platforms.
- Moving on incline surfaces like stairs and ramps.
- Basic movement (Run and walk).
- Patrol routes or points.
- Investigating around a point of interest.

---

# Bosses

## The Cult Leader
- Avoids the player, teleporting, and creating vantage points with the environment.
- Raises and lowers platforms, and creates points to throw the shield.
- A lot of chasing and moving around.  

---

## The Perfect Host
- Red, a whole lotta red
- Overwhelming the player with a barrage of range attacks.
- Teleporting around the player to get up close to attack.
  - Block bitch block…
- Raises and lowers platforms, and creates points to throw the shield.
- A protective shield that dispels energy points that the player will need to break.
- Throw enemies into the mix during phases.

---

## The Cult General
<b>NOTE:</b> proposed alternate title: Elder \<Insert First Name Here\>
- Big brute with 2 Gatlin guns.
- Weak point on its back.
- Mixes abilities similar to the Heavy and Range Cultsman.
- Slow.
- Heavily armored, it takes heavily reduces the damage.
  - Emphasize hitting the weak point (unsubtle glowing spot?).
- Environmental destruction with Unreal's chaos physics.

---
