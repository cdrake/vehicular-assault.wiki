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

**Overall Game Concepts**  
*Vehicular Assault* is a turn-based tactical combat game inspired by *Steve Jackson's Car Wars*. The player controls a customized vehicle outfitted with weapons, armor, and gadgets, and must outmaneuver and outgun enemies in various urban and desert arenas. The gameplay incorporates both *formal elements* (rules, actions, win conditions) and *dramatic elements* (challenge, narrative conflict, surprise) to provide a deeply strategic and replayable experience.

**Game Genre and Related Games**  
- **Turn-based strategy/tactics** – similar to *Into the Breach*, *Advance Wars*, and *Car Wars*.  
- **Vehicular combat** – shares elements with *Twisted Metal* and *Mad Max*.  
- The game blends classic tabletop RPG customization (like *Car Wars*) with modern digital tactics.

![Car Wars](https://upload.wikimedia.org/wikipedia/en/f/f4/Carwars.jpg)

---

### Gameplay Features and Mechanics

**Interactions and Rules**  
- Players control one vehicle at a time.  
- Movement and attacks are governed by a turn-based system.  
- Line-of-sight and terrain affect targeting.  
- Players can use special abilities based on components (turrets, mines, smokescreens).  

**Objectives and Conflict**  
- Win by destroying all enemy vehicles or capturing control points.  
- Lose by having your vehicle destroyed.  

**Menus and Interfaces**  
- Main menu: Start Game, Options, Exit  
- In-game HUD: Vehicle health, action points, weapon cooldowns  

**Turn Sequence**
```mermaid
flowchart TD
  Start --> Plan
  Plan --> Movement
  Movement --> Move1
  Move1 --> Check1
  Check1 --> Move2
  Move2 --> Check2
  Check2 --> Move3
  Move3 --> Check3
  Check3 --> Firing
  Firing --> Targeting
  Targeting --> Roll
  Roll --> Damage
  Damage --> Status
  Status --> End
  End --> Start

  Start[Start of Turn]
  Plan[Plan Speed and Maneuvers]
  Movement[Movement Phase]
  Move1[Move Vehicles Phase 1]
  Check1[Control Roll or Hazard Check]
  Move2[Move Vehicles Phase 2]
  Check2[Control Roll or Hazard Check]
  Move3[Move Vehicles Phase 3]
  Check3[Control Roll or Hazard Check]
  Firing[Firing Phase]
  Targeting[Choose Targets]
  Roll[Roll To Hit]
  Damage[Resolve Damage]
  Status[Check Vehicle Status]
  End[End of Turn]
```

> _Image: Insert ui_mockup.png here_

---

## Technical Design

**Game Engine, Platform, Other Software**  
- Engine: Babylon.js + React  
- Target Platform: Web (desktop, mobile optional)  
- Modeling: Blender  
- Asset Format: glTF (.glb)  

**Scene State Diagram**

```mermaid
graph TD
  MainMenu --> GameStart
  GameStart --> CombatPhase
  CombatPhase --> Victory
  CombatPhase --> Defeat
```

**Game Object / Component Diagrams**
```mermaid  
graph TD
  PlayerCar -->|has| PositionComponent
  PlayerCar -->|has| HealthComponent
  PlayerCar -->|has| WeaponComponent
  EnemyCar -->|has| PositionComponent
  EnemyCar -->|has| HealthComponent
  EnemyCar -->|has| WeaponComponent
  EnemyCar -->|has| AIControllerComponent
  Projectile -->|has| DamageComponent
  Obstacle -->|has| CollisionComponent
```
**Game Object List**  
- `PlayerCar` – controllable vehicle prefab, includes weapon slots, armor, mobility  
- `EnemyCar` – AI-controlled vehicle, different archetypes (light scout, heavy tank)  
- `Projectile` – spawned on attack, handles collision and damage  
- `Obstacle` – static object, affects movement and visibility  

**Component List and Flowcharts**  
- `PositionComponent` – base transform, managed by Babylon.js  
- `WeaponComponent` – custom logic for firing, cooldowns (not built-in)  
- `AIControllerComponent` – decision trees, basic pathfinding  


**Class Hierarchy
### Game Object Class Hierarchy

```mermaid
classDiagram
  GameObject <|-- Vehicle
  Vehicle <|-- PlayerCar
  Vehicle <|-- EnemyCar
  GameObject <|-- Projectile
  GameObject <|-- Obstacle

  class GameObject {
    +string id
    +Component[] components
    +update()
  }

  class Vehicle {
    +mountWeapon()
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
```
---

## Art List

**Visual Assets**  
- Player Vehicle (3D model, .glb) – modular parts (turret, armor, wheels)  
- Enemy Vehicles (light, medium, heavy)  
- Arena Maps – tile-based scenes (urban and desert)  
- UI Icons – weapon, shield, action points  

**Animated Sequences**  
1. Turret rotation and firing  
2. Vehicle destruction (explosion + smoke)  
3. Acceleration animation (dust, engine flare)  

**Audio Assets**  
- Weapon fire (OGG)  
- Explosion (OGG)  
- Engine rev (OGG)  
- Power-up activate (OGG)  
- Menu click (OGG)  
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
