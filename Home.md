# Vehicular Assault: A Game Design Wiki

## Title Page
**Name of the Game**: Vehicular Assault  
**Development Team**: CK Interactive  
**Team Members**:  
- Chris Drake  
- Kara Wacenske  
- Ayush Parambath

---

## Game Design

### Overview
#### Overall Game Concepts
Vehicular Assault is a real-time, physics-based vehicular combat game inspired by the tactical design of Steve Jackson's Car Wars.

While Car Wars and many classic tactical games (Into the Breach, Advance Wars) are turn-based, Vehicular Assault reimagines these ideas as a fast-paced simultaneous-action experience. Players still customize vehicles with weapons, armor, and gadgets, but combat plays out live, with all players and enemies acting at the same time.

Our goal is to capture the strategic depth of tactical games while delivering the immediacy and intensity of real-time driving combat.

As a player your goal is to choose a storyline you want to play and complete the objectives that are given from that storyline. For example in the storyline "Turbo Tech Takedown" your main goal is to track down the prototype stolen and leave your vehicle unscathed.

#### Game Genre and Related Games
<img src="https://github.com/user-attachments/assets/638f7acf-adcb-41fe-bd36-6c814538184a" height="300" />  

- **Inspiration from turn-based tactics** – Car Wars, Into the Breach, Advance Wars.

<img src="https://github.com/user-attachments/assets/6c7f453c-acf2-4f7b-b1f5-3cc725e6ca46" height="300" />  

- **Real-time vehicular combat** – Twisted Metal, Mad Max.
- **Customization and RPG elements** – design your own car loadouts, balancing speed, weapons, and durability.

<img src="https://github.com/user-attachments/assets/14960b13-3468-44c6-9864-b71068a825a0" height="300" />  
<img src="https://github.com/user-attachments/assets/cdaf65c8-84d3-4ef0-8bfd-e3976961e108" height="300" /> 

- **Storyline inspiration** - Mario Cart, Spy Kids, Grand Turismo

---

### Gameplay Features and Mechanics
#### Interactions and Rules

- Players control one vehicle in real time using keyboard/gamepad.

- Movement, steering, ramming, and firing all happen simultaneously.

- Physics-based collisions determine damage when ramming.

- Players equip their vehicles with tactical gear such as oil slick dispensers, caltrop droppers, or smokescreen generators to hamper pursuers.

- Environmental obstacles and terrain add tactical positioning challenges.

- Opponents use AI to drive and fight simultaneously.

#### Objectives and Conflict

- Win by destroying all enemy vehicles or completing map objectives.
- Lose by having your vehicle destroyed.
- Optional respawn modes for multiplayer or single-player wave challenges.
- For example, there is a storyline for each different character chosen. Each of the characters will have to get into a vehicular assault but for different reasons. One of them is saving their prototype from the rogue divisions and is in a high speed chase with a convoy to secure the prototype to save the city.

#### Menus and Interfaces
- Main menu: Start Game, Continue, Select Mission and Options
- In-game HUD: Vehicle health, weapon status, score
---
**Controls and HUD**

![screen_prototype](https://github.com/user-attachments/assets/ab9bf393-1ec8-4090-a16a-9bb9888e12fe)

- `HUD Elements` – overlay on-screen during gameplay to show critical info:  
  - `Health Bar` – horizontal bar at top-right indicates vehicle durability.  
  - `Weapon Status` – icons or text in top right showing equipped primary and secondary weapons with cooldown timers.  
  - `Equipment Readiness` – indicator in top right for tactical gear (oil slicks, caltrops, smokescreen), with availability or cooldown display.  
  - `Crosshair / Aim Reticle` – centered on screen for turret aiming, rotates with mouse movement.  
  - `Minimap` – optional small map in bottom right corner showing arena layout and positions of enemies, allies, and obstacles.  
  - `Score / Objective Tracker` – top left listing current objective status and score tally.  
  - `Speedometer` – dial or numeric display under tactical gear for current vehicle speed.
  - `Steering Wheel` - Shows turning and doubles as mobile control for turns
  - `Fire Button` - Shows weapon ready and doubles as mobile control for firing primary weapon
  - `Oil | Smoke | Caltrops` - Shows tactical gear readiness and doubles as mobile control deploying tactical gear  

- `Controls` – typical input mapping for PC (keyboard + mouse):  
  - `W / Up Arrow` – accelerate  
  - `S / Down Arrow` – brake / reverse  
  - `A / Left Arrow` – turn left  
  - `D / Right Arrow` – turn right  
  - `Mouse Movement` – aim and rotate weapon turrets  
  - `Left Mouse Button` – primary weapon fire  
  - `Right Mouse Button` – secondary weapon fire (if equipped)  
  - `Spacebar` – deploy tactical gear (oil slicks, caltrops, smokescreen)  
  - `Mouse / Right Stick` – adjust camera (if free-camera mode is implemented)  


## HUD Concept Art
<img height="300" alt="IMG_2242" src="https://github.com/user-attachments/assets/0e641f6e-de99-440a-a8ca-6f2f8c57ab1b" />

---

## Technical Design

**Game Engine, Platform, Other Software**  
- Engine: Babylon.js + React  
- Target Platform: Web (desktop, mobile optional)  
- Modeling: Blender  
- Asset Format: glTF (.glb)  

**Scene State Diagram**

```mermaid
stateDiagram-v2
  [*] --> MainMenu
  MainMenu --> ScenarioSelect
  ScenarioSelect --> LoadScene
  LoadScene --> CombatPhase
  CombatPhase --> EvaluateObjectives
  EvaluateObjectives --> Victory: Objectives Completed
  EvaluateObjectives --> Defeat: Objectives Failed
  Victory --> ResultsScreen
  Defeat --> ResultsScreen
  ResultsScreen --> MainMenu
```
**Real Time Game Loop**
```mermaid
sequenceDiagram
  participant Player
  participant InputSystem
  participant WeaponSystem
  participant EquipmentSystem
  participant PhysicsEngine
  participant Renderer

  loop Every Frame
    Player->>InputSystem: Provide driving & aiming controls
    InputSystem->>PhysicsEngine: Apply forces (acceleration, steering)
    InputSystem->>WeaponSystem: Check fire input
    WeaponSystem->>PhysicsEngine: Spawn projectiles
    InputSystem->>EquipmentSystem: Check deploy input
    EquipmentSystem->>PhysicsEngine: Spawn traps (oil slicks, caltrops)
    PhysicsEngine->>Player: Update position, collisions
    PhysicsEngine->>Renderer: Scene state
    Renderer->>Player: Draw frame
  end
```
***AI Controller State Diagram***
```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Patrol: Start routine
  Patrol --> Pursue: Player detected
  Pursue --> Attack: In firing range
  Attack --> Pursue: Player out of range
  Pursue --> Retreat: Low health
  Attack --> Retreat: Low health
  Retreat --> Idle: Regain health or lose player
```
***AI [OODA loop](https://en.wikipedia.org/wiki/OODA_loop)***
```mermaid
flowchart TD
  Start --> IsPlayerVisible{Player Visible?}
  IsPlayerVisible -- No --> Patrol
  IsPlayerVisible -- Yes --> IsInRange{In Firing Range?}
  IsInRange -- Yes --> Attack
  IsInRange -- No --> Pursue
  Attack --> IsHealthLow{Low Health?}
  Pursue --> IsHealthLow
  IsHealthLow -- Yes --> Retreat
  IsHealthLow -- No --> Continue
```
**Game Object / Component Diagrams**  
```mermaid
graph TD
  PlayerCar -->|has| PositionComponent
  PlayerCar -->|has| HealthComponent
  PlayerCar -->|has| WeaponComponent
  PlayerCar -->|has| EquipmentComponent

  EnemyCar -->|has| PositionComponent
  EnemyCar -->|has| HealthComponent
  EnemyCar -->|has| WeaponComponent
  EnemyCar -->|has| EquipmentComponent
  EnemyCar -->|has| AIControllerComponent

  Projectile -->|has| DamageComponent

  Obstacle -->|has| CollisionComponent

  Weapon -->|has| FireComponent
  Weapon -->|has| RateOfFireComponent
  Weapon -->|has| CooldownComponent
  Weapon -->|has| DamageComponent

  TacticalGear -->|has| DeployComponent
  TacticalGear -->|has| EffectComponent
  TacticalGear -->|has| DurationComponent
  TacticalGear -->|has| CooldownComponent
```
**Game Object List**  
- `Player Car` – controllable vehicle prefab, includes weapon slots, armor, mobility  
- `Enemy Car` – AI-controlled vehicle, different archetypes (light scout, heavy tank)
- `Weapon` - Mounted item for firing projectiles (machine guns, rockets).
- `Tactical Gear`- Mounted item for deploying traps (oil slick dispensers, caltrop droppers, smokescreens).  
- `Projectile` – spawned on attack, handles collision and damage  
- `Obstacle` – static object, affects movement and visibility  

**Component List and Flowcharts**  
- `PositionComponent` – base transform, managed by Babylon.js  
- `HealthComponent` – tracks vehicle durability  
- `WeaponComponent` – manages mounted weapons and firing logic  
- `EquipmentComponent` – manages mounted tactical gear and deployment logic  
- `AIControllerComponent` – controls enemy vehicle behavior and pathfinding  
- `FireComponent` – handles weapon firing input and projectile spawning  
- `CooldownComponent` – tracks weapon cooldown timers  
- `DamageComponent` – defines damage values for projectiles or collisions  
- `DeployComponent` – handles tactical gear deployment actions  
- `EffectComponent` – describes the effect type of tactical gear (oil slick, caltrops, smokescreen)  
- `DurationComponent` – tracks how long deployed tactical gear remains active in the scene  
- `CollisionComponent` – defines obstacle or hazard collision detection  


**Game Object Class Hierarchy**  
```mermaid
classDiagram
  GameObject <|-- Vehicle
  Vehicle <|-- PlayerCar
  Vehicle <|-- EnemyCar
  GameObject <|-- Projectile
  GameObject <|-- Obstacle
  GameObject <|-- Weapon
  GameObject <|-- TacticalGear

  class GameObject {
    +string id
    +Component[] components
    +update()
  }

  class Vehicle {
    +mountWeapon()
    +mountGear()
    +moveTo(position)
  }

  class PlayerCar {
    +handleInput()
  }

  class EnemyCar {
    +AIControllerComponent
  }

  class Projectile {
    +damage: number
    +explode()
  }

  class Obstacle {
    +isStatic: true
  }

  class Weapon {
    +fire()
    +rateOfFire: number
    +cooldown: number
    +damage: number
  }

  class TacticalGear {
    +deploy()
    +effectType: string
    +cooldown: number
    +duration: number
  }
```
---

## Art List

**Compound / Composite Visual Assets**  
- `Arena Maps` – assembled from modular tile prefabs (urban grid, desert highway, arena layout)  
- `Player Vehicle` – modular parts combined into a controllable vehicle (turret, armor, wheels)  
- `Enemy Vehicles` – variations combining shared components (light, medium, heavy)  

**Prefab Visual Assets**  
- `Weapon` – individual mounted assets (turret, machine gun, rocket launcher, flame thrower)  
- `Tactical Gear` – deployable devices (oil dispensers, smokescreen generators, caltrop droppers)  
- `Projectile` – bullet, rocket, flame particle prefabs  
- `Obstacle` – static environmental objects (barriers, walls, debris)  


**Animated Sequences**  
1. Splash / Scene Loading Screen with jumping, shooting car (Prefab) 
2. Enemy destruction replay (Dynamic) 
3. Completing a race (Prefab)

**Animated Actions/Articulations**
1. Wheels turning
2. Turret movement
3. Weapon Fire
4. Tactical Gear Deployment

**Audio Assets**  
- Weapon fire (OGG/WAV)  
- Explosion (OGG/WAV)
- Engine cruise (OGG/WAV)  
- Engine rev (OGG/WAV)
- Tire squeal (OGG/WAV)
- Machine gun fire (OGG/WAV)
- Flame thrower (OGG/WAV)
- Rocket (OGG/WAV)  
- Tactical gear activate (OGG/WAV)  
- Menu click (OGG/WAV)  
- Background Music: Synthwave Combat Loop (MP3)

---

## Schedule

Week | Task Type | Description
-- | -- | --
1 | Planning | Define game concept, scope, and core mechanics.
2 | Research | Review Babylon.js setup, physics engines, and Blender workflow.
3 | Modeling | Create car model, wheels, and basic environment assets.
4 | Programming | Implement car movement, camera controls, and collisions.
5 | Programming | Add UI elements, scoring, and polish interactions.
6 | Testing & Deployment | Playtest, fix bugs, and prepare final submission.


---

*All visual aids and screenshots will be stored in `/images/` of the GitHub repo and referenced accordingly.*

## Development Log

| Week | Task Type     | Description |
| ---- | -------------- | ----------- |
| 1    | Setup          | Created project scaffold with Vite and React/TypeScript template. Installed Babylon.js with React plugin. Created initial repository. |
| 1    | Documentation  | Created Wiki and issue backlog. Set up deploy workflow for GitHub Pages. Updated `index.html` title. |
| 1    | Research       | Watched Blender car modeling tutorial (first 18 minutes). |
| 1    | Modeling       | Started creating first car model in Blender. |
| 1    | Audio          | Researched copyright-free music in YouTube Studio Audio Library. |
| 1    | Programming    | Added map loading (materials, lighting, primitives). Implemented routing with state management. Added universal camera with control switching and above-ground constraints. |
| 1    | Programming    | Created VFX page with particle effects and sound. Downloaded spark sound from freesound.org. |
| 1    | Documentation  | Created storyline Wiki page. Updated game loop flowchart in Wiki. |
| 1    | Modeling       | Started storyline 1 design. |
| 1    | Programming    | Added WASD controls for car. Constrained arc rotate camera above ground. |
| 2    | Modeling       | Worked on steerable car model. Experimented with physics engine. Finished storyline 1. |
| 2    | Modeling       | Started storyline 2. Created new car model with separate wheels and chassis. |
| 2    | Modeling       | Created and finished storyline 3. |
| 2    | Modeling       | Worked on steerable pivots for wheels. |
| 3    | Setup          | Installed Havoc physics engine. |
| 3    | Programming    | Used Babylon.js example code to make steerable car. Updated car model geometry for individual wheels. Merged into main. |
| 3    | Documentation  | Created Contributing Wiki page. |
| 3    | Programming    | Added mobile controls. Added JSON map loading. Reviewed Babylon.js collision techniques in forums. |

