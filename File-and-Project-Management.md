# File Structure

<p align="center">
  <img alt="FileStructures" src="https://github.com/user-attachments/assets/18ba5b94-6870-43a9-b20d-20e3b4a5a5d8" />
</p>

---

All assets and systems are organized within the Content folder, which serves as the central workspace for the project. Inside this directory, files are grouped by discipline and functionality, such as SFX, Game, Proto, Levels, Characters, UI, Music, and Art and Visuals, making it easier to locate and manage content across teams.

Each category is further structured into specialized subfolders such as systems, managers, assets, and development tools, ensuring a clear separation between gameplay logic, supporting systems, and production assets.

This structure is designed to support efficient collaboration, maintain clear separation of concerns, and scale with the project as it grows. Keeping files organized and responsibilities well defined also helps minimize merge conflicts and reduces friction during development.

---

# Task

## Locating task in GitHub

<p align="center">
  <img alt="Task Location" src="https://github.com/user-attachments/assets/622cdc9b-b0b9-45cc-86ba-cda26419c56f" />
</p>

Navigate to the GitHub repository, click on the Projects tab, then choose one of the task boards to view its contents.

---

## Task board

<p align="center">
  <img alt="Task board" src="https://github.com/user-attachments/assets/ed5691fe-0d25-4f75-8875-331b5773bbd6" />
</p>

This serves as the central hub for development, organizing all tasks, priorities, and ongoing work in a clear and accessible way. It provides a structured overview of what needs to be completed, what is currently in progress, and how different parts of the project connect.

We will maintain three separate project boards throughout development, each aligned with a key phase of the production pipeline:

> **Pre-Production Tasks:**  
> Focuses on planning, research, and foundational setup. This includes concept development, design documentation, prototyping core mechanics, establishing technical pipelines, and defining the overall vision and scope of the project.

> **Development Tasks:**  
> Covers the full production phase where systems, mechanics, and content are actively created and implemented. This includes gameplay programming, AI behavior, level design, asset creation, integration, and iterative testing to refine the player experience.

> **Build-Up to Release Tasks:**  
> Centers on polishing and preparing the project for launch. This includes bug fixing, performance optimization, UI/UX refinement, final audio and visual polish, playtesting, and ensuring overall stability and quality for release.

---

## Assigning task

<p align="center">
  <img alt="As" src="https://github.com/user-attachments/assets/a023f922-0fd5-49c4-88f5-d5243ef6851a" />
</p>

Developers will be assigned tasks by the project lead to ensure clear ownership and accountability across the project. Each task is intended to have a single owner to maintain focus, reduce overlap, and streamline communication.

However, developers are also encouraged to take initiative. If a task is unassigned and not currently in progress, team members may step in and claim it. Just let the project lead know and update the task.

By default, tasks will be limited to one developer at a time. In cases where a task is more complex, time-sensitive, or requires collaboration across disciplines, multiple developers may be assigned. These exceptions will be determined based on the task’s scope, priority, and current development needs.

---

## Task labels

<p align="center">
  <img width="282" height="94" alt="Labels" src="https://github.com/user-attachments/assets/98195a87-94ae-4165-8941-c90e26484577" />
</p>

Tasks are categorized by discipline to streamline workflow and improve collaboration across the team. These categories include Level Design, Project Management, Gameplay, AI, Framework, Art & Visuals, Documentation, and Sound & Audio. Each category contains its own set of tasks, allowing team members to quickly locate relevant work, track progress, and maintain focus within their area of expertise.

---

## Task stats

<p align="center">
  <img width="288" height="318" alt="Task stats" src="https://github.com/user-attachments/assets/f0ebf3d5-de42-49f9-bfe4-ab692317f9b6" />
</p>

Each task includes key status information to clearly communicate its importance, progress, and placement within the development pipeline.

> * Priority: Indicates the urgency and importance of the task (e.g., Low, Medium, High, Critical), helping developers focus on what matters most.

> * Time Duration: Provides an estimated timeframe for completion, enabling better planning, workload distribution, and milestone tracking.

> * Status: Reflects the current state of the task (e.g., Not Started, In Progress, Blocked, Completed), giving quick insight into progress.

> * Phase: Identifies which stage of development the task belongs to (Pre-Production, Development, or Build-Up to Release), ensuring tasks are aligned with the overall project timeline.

---

## Relationships

<p align="center">
  <img width="298" height="279" alt="Relationship" src="https://github.com/user-attachments/assets/beb42b60-edc4-492a-b05f-f2d9db144dfb" />
</p>

Tasks must be structured using hierarchical relationships to clearly represent dependencies and workflow. Each task can have a parent task, meaning its progress is directly dependent on the completion of that higher-level task.

Child tasks should not be started until the parent task has been completed. This ensures that all prerequisite work is finished first, maintaining a logical development sequence and reducing the risk of rework or misalignment.

---

# Repo Management

<img width="842" height="361" alt="Untitled Diagram" src="https://github.com/user-attachments/assets/a0866e91-afe7-4e5b-8f2b-9c2ff52e2df8" />

The Main branch will serve as the stable, up-to-date version of the project and will not be modified directly. It acts as the official build branch, meaning all production-ready builds will be created from this branch. Only thoroughly tested and validated changes should ever reach Main.

A secondary branch, Test, will be used as the integration and validation layer. All new features, systems, and fixes are merged into Test first, where they are reviewed and tested to ensure stability and compatibility before being promoted to Main.

Developers will create their own branches off the Test branch. This ensures that all active development is based on the most recent integrated work, reducing conflicts and improving consistency across the team.

We will perform weekly merges every Saturday, integrating completed work into the Test branch and generating a test build regardless of the project’s current state. If we get build errors, those will be a imediatly promoted to the highest priority and must be fixed ASAP.

---

# Coding Practices

All development work should follow consistent coding standards to ensure readability, maintainability, and scalability across the project.

We will be using Unreal Engine’s Blueprints, a visual scripting system designed to make gameplay logic more accessible and easier to understand across the entire team. This approach allows both programmers and non-programmers to quickly interpret and contribute to gameplay systems.

However, Blueprints also introduce a key challenge at scale: as systems grow in complexity, they can become difficult to read, debug, and maintain. Large or overly connected graphs can reduce clarity and make it harder to quickly understand logic flow or identify issues.

To address this, Blueprint development should prioritize:

> * Modular design, breaking systems into smaller, reusable Blueprint components

> * Clear organization, using comments, rerouting nodes, and consistent layout practices

> * Separation of concerns, avoiding overly complex or multi-purpose graphs

> * Readable flow, ensuring logic can be followed step-by-step without confusion

Since I do not want to make this document way too long, I highly recommend watching this video. It is a long video, but it contains a lot of useful things to keep in mind when developing systems for this game. 

https://youtu.be/i_7p8-DE15g?si=bYuaZCYzDZo8rEHg

---

# Weekly Meetings

We will hold weekly development meetings to ensure consistent communication and alignment across the team. These meetings will serve as a structured checkpoint for the project’s progress and overall direction.

During each session, we will:

> * Review current development progress across all teams and disciplines

> * Go over active tasks, updates, and any blockers

> * Reassess priorities and adjust workloads if needed

> * Perform scheduled merges into Main, ensuring stable integration of completed work

---

