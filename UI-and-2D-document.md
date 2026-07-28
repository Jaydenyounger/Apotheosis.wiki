# General Design

The game's user interface is presented through **Jack's cybernetic eye implant**, which projects a heads-up display (HUD) directly into his field of vision. Rather than feeling detached from the world, every interface element is designed to be part of the game's fiction, reinforcing the cyberpunk setting while providing the player with essential gameplay information.

The interface combines **2D screen-space elements** with **3D world-space widgets** to create a clean and immersive experience. Core player information remains fixed to the screen for readability, while contextual information is displayed directly within the environment.

## Design Philosophy

The UI should be minimal, readable, and immersive. Information should only be presented when it benefits the player, reducing unnecessary visual clutter while maintaining quick access to important gameplay feedback.

The visual style is inspired by futuristic holographic displays, using subtle animation, transparency, and emissive effects to communicate information without distracting from the environment.

## Interface Elements

### 2D HUD

The following elements will be displayed directly on the player's HUD:

- Health
- Shield status
- Weapon
- Interaction prompts
- Objective updates
- Investigation and scanning interface
- Pause and player menus

### 3D World-Space UI

World-space interface elements provide contextual information without breaking immersion.

These include:

- Enemy awareness indicators.
- Enemy health bars (when applicable).
- Objective markers.
- Investigation highlights.
- Interactive object prompts.
- Environmental scan results.

## Visual Style

The interface should emphasize a clean, holographic aesthetic that complements the game's science-fiction setting.

The primary characteristics are:

- Thin geometric lines and angular UI shapes.
- Soft glow and emissive materials.
- Smooth transitions and subtle animations.
- Minimal visual clutter.
- Clear hierarchy of information.
- A seamless blend of 2D HUD elements and 3D world-space widgets.

## UI Design References

<table>
<tr>
<td align="center">
<img src="https://github.com/user-attachments/assets/8b01d348-e159-4cbc-aba6-70e498cdc2ef" alt="UI Reference 1" width="300">
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/a674ad2a-6607-4e5a-9baf-76e3452723c3" alt="UI Reference 2" width="300">
</td>
</tr>
</table>

<table>
<tr>
<td align="center">
<img src="https://github.com/user-attachments/assets/b6c69a44-3e14-4562-ba4c-2661c525bfe3" alt="UI Reference 3" width="650">
</td>
</tr>
</table>

## The Main Menu

The main menu is the only part of the interface that intentionally breaks the project's diegetic UI philosophy. Rather than being displayed through Jack's cybernetic eye, it exists as its own interactive environment, allowing the player to immediately become immersed in the role of a private investigator before gameplay begins.

The menu is presented as an **investigation room** located within a small, aging office. The space should feel lived-in and authentic, featuring worn furniture, overflowing filing cabinets, evidence boards covered in photographs and notes, stacks of case files, scattered documents, and investigative equipment. Warm desk lamps provide the primary source of illumination, contrasting with the otherwise dark office to create a moody, noir-inspired atmosphere.

Instead of navigating a traditional menu, players interact with objects throughout the room to access the game's features. This approach reinforces the investigative theme while providing a memorable introduction to the world before the narrative officially begins.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b41941dc-c8dc-48f0-bdb9-eb10c851ff34"
       alt="Main Menu Inspiration"
       width="340">
</p>

# Main menu
### Overview

We will be using the main menu system developed for Burnfront, allowing us to display an interactive 3D scene while seamlessly transitioning between different sections of the menu. This approach provides a more immersive user experience and enables additional menu options to be presented within the same 3D environment rather than through traditional UI screens.

The main menu will be presented as an interactive investigation room located within a small, aging office. The environment should feel dark and lived-in, featuring worn furniture, filing cabinets, evidence boards, scattered documents, and subtle ambient lighting. This setting serves as an introduction to the game's mystery-driven atmosphere while providing players with access to standard menu functions.

### Layout

<p align="center">
  <img src="https://github.com/user-attachments/assets/e64dc2bf-55dc-43b6-89c6-f42c532a736f"
       alt="PS Main Menu"
       width="900">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/0a6b62ff-d729-42c5-8e34-8384919af352"
       alt="Starting Game"
       width="900">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/27ecffbe-d8e1-4f1c-886c-162a824b9937"
       alt="Credits"
       width="900">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/4af9783e-5627-4a0d-824d-46f65961f0cb"
       alt="Exit Game"
       width="900">
</p>

---

# Player menu
### Overview

The Player Menu serves as the primary interface for viewing player-specific information.

### Layout

<p align="center">
  <img src="https://github.com/user-attachments/assets/0fc538fa-2607-4d67-afab-fc56c6830cde"
       alt="Player UI"
       width="900">
</p>

---

# Pause/Player Menu
### Overview

The Pause/Player Menu temporarily pauses gameplay and provides the player with access to essential game functions. From this menu, players can resume their current session, view collected logs, return to the main menu, or exit the game.

### Layout

<p align="center">
  <img src="https://github.com/user-attachments/assets/acd85cbc-d1c2-4043-af1b-202fe9b5ba87"
       alt="Paused Main"
       width="900">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/502c8e7e-6a18-4bea-a8a9-3471f380e68f"
       alt="Logs"
       width="700">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/b28d7358-b4ac-4842-bc96-bb6f9e38b2b4"
       alt="Return to Main Menu"
       width="900">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/32a032d6-2523-4061-8f3c-aff7f4ed6fe7"
       alt="Exit"
       width="900">
</p>

---

# Interactable objects
### Overview

This 3D widget will appear above items or objects that the player can interact with. It provides clear visual feedback to indicate available interactions and helps guide the player's attention toward important gameplay elements within the environment.

### Layout

<p align="center">
  <img src="https://github.com/user-attachments/assets/407d8cd3-2748-4628-8d16-7242e31940b2"
       alt="Item"
       width="900">
</p>

---

# Enemy UI
### Overview

Enemy information will be displayed above enemies during gameplay. This system consists of two primary UI elements:
* Aggression Meter: A progress bar that displays the enemy's current aggression state. The meter fills vertically from the bottom to the top, providing the player with visual feedback on the enemy's awareness or hostility level.
* Enemy Information Display: A UI element that displays important enemy details, such as current health, shield status, and other relevant combat information.

### Layout

<p align="center">
  <img src="https://github.com/user-attachments/assets/4628a5b7-ec87-4fc6-be19-d469b1839104"
       alt="Enemy UI"
       width="900">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/61905143-aacb-4def-ab57-f3c767fa3a15"
       alt="Detection Eye Indicator"
       width="500">
</p>

---

# Investigation
### Overview

This is a toggleable interface that the player can switch between during gameplay. When the player enters and activates an Investigation, the Player Menu will be hidden, and this UI will appear in its place. The Investigation UI will display relevant information related to the investigation, providing the player with details, objectives, and other important data needed to progress.

### Layout

<p align="center">
  <img src="https://github.com/user-attachments/assets/c5243d98-dcbf-46f5-9f46-1629c7bf2f0f"
       alt="Investigation Icon"
       width="900">
</p>

---

# Death screen
### Overview

When the player dies, this will show up.

### Layout

<p align="center">
  <img src="https://github.com/user-attachments/assets/e0a72f34-50f4-470c-a1cd-16d3d8a5c0a3"
       alt="Game Over"
       width="900">
</p>

---

# Game Logo

### Design

---

# Game Icon
### Overview

These Icons will be used for the shortcut for the execution file of the game.

### Design

---

# ArtSation Display Template
### Overview

This template is used by the artists on the team to showcase and upload their work. It provides a consistent format for displaying completed assets, concepts, and other artistic contributions created throughout the development of **Apotheosis**.

Artists are encouraged to use this template when presenting their work to maintain organization and ensure all necessary information is included.

### Design

<p align="center">
  <img src="https://github.com/user-attachments/assets/0eb62092-bbc0-49ae-aee8-36cd1ed94ecd"
       alt="Player State Layout Diagram"
       width="900">
</p>