# Physics World Architecture

## Core Components on Backend

### `/src/physics/`

- **PhysicsWorld.js**: Central physics coordinator, manages all entities and collision detection
- **TileMap.js**: Grid-based collision system for static obstacles
- **BoundingBox.js**: AABB collision detection for dynamic entities

### `/src/game/`

- **Game.js**: Game state manager, spawns players and coordinates game flow
- **Map.js**: Entity factory, creates static/dynamic entities from map scripts

### `/src/game_entities/`

- **Entity.js**: Base class with position, size, and bounding box
- **PhysicsEntity.js**: Extends Entity with velocity, forces, and physics simulation
- **StaticEntity.js**: Immobile entities (blocks, lazers, checkpoints)
- **Dynamic entities**: Players, bouncy balls, powerups with full physics

## Physics Pipeline

1. **Game.js** creates entities via **Map.js** factory
2. **PhysicsWorld** registers entities in appropriate lists (static/dynamic)
3. **TileMap** handles grid-based collisions with static obstacles
4. **BoundingBox** performs AABB collision detection between dynamic entities
5. **PhysicsEntity** applies forces, updates velocity, and resolves collisions
6. **Game.js** broadcasts state changes to clients

## Optimization Features

- **Spatial partitioning**: TileMap divides world into grid cells
- **Lazy updates**: Only changed entities are sent to clients
- **Collision culling**: BoundingBox intersection tests before detailed collision
- **Force accumulation**: Multiple forces applied per frame, processed once
- **Elastic collisions**: Momentum transfer with configurable restitution

## Entity Hierarchy

```
Entity (base)
├── StaticEntity (immobile)
│   ├── BlockEntity
│   ├── LazerEntity
│   ├── CheckpointEntity
│   └── FinishPortalEntity
└── PhysicsEntity (dynamic)
    ├── PlayerEntity
    ├── BouncyBall
    └── PowerupEntity
```
