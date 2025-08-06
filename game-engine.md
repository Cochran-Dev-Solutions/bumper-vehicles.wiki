# Game Engine 🎮

## Overview

The Bumper Vehicles game engine follows a **client-server architecture** where the backend handles physics, game logic, and state management, while the frontend handles rendering, user input, and visual representation. Real-time communication is provided via WebSocket.

## Architecture

### Backend Components

**Game Class** (`apps/server/src/game/Game.js`)

- Main game orchestrator managing entire game sessions
- Handles game state, player management, and entity coordination
- Controls game flow (waiting, playing, inactive)

**Physics World** (`apps/server/src/physics/PhysicsWorld.js`)

- Physics engine handling collision detection and entity management
- Integrates with tile map system for spatial optimization
- Tracks entity changes for state synchronization

### Entity System

The backend uses a hierarchical entity system located in `apps/server/src/game_entities/`:

**Static Entities** (`static/` directory):

- `BlockEntity` - Immovable obstacles and walls
- `CheckpointEntity` - Race checkpoints and progress markers
- `FinishPortalEntity` - Race finish line and victory condition
- `LazerEntity` - Hazardous obstacles that damage players

**Dynamic Entities** (`dynamic/` directory):

- `PlayerEntity` - Controllable player vehicles
- `BouncyBallEntity` - Physics-based interactive objects
- `PowerupEntity` - Collectible power-ups and bonuses

### Frontend Components

**Actor System** (`packages/client-logic/src/core/actors/`)

- Mirrors backend entity system for visual representation
- Each backend entity has corresponding frontend actor
- Handles rendering and visual updates

**Game Renderer** (`packages/client-logic/src/core/rendering/GameRenderer.js`)

- Main frontend component managing state, actors, and rendering
- Uses p5.js for visual rendering
- Handles camera control and UI integration

## Class Hierarchies

### Backend Entity Hierarchy

```
Entity (Base Class)
├── StaticEntity
│   ├── BlockEntity
│   ├── CheckpointEntity
│   ├── FinishPortalEntity
│   └── LazerEntity
├── PhysicsEntity
│   ├── PlayerEntity
│   ├── BouncyBallEntity
│   └── PowerupEntity
```

### Frontend Actor Hierarchy

```
GameActor (Base Class)
├── StaticActor
│   ├── BlockActor
│   ├── CheckpointActor
│   ├── FinishPortalActor
│   └── LazerActor
├── DynamicActor
│   ├── PlayerActor
│   ├── BouncyBallActor
│   └── PowerupActor
```

For detailed class diagrams and relationships, see the UML diagrams in `uml-diagrams.md`.

## State Management

### State Flow

1. **Server State** - Backend maintains authoritative game state
2. **State Transmission** - Server sends updates via WebSocket
3. **Client Processing** - Frontend processes state and updates actors
4. **Visual Rendering** - Actors render based on current state

### Change Tracking

- Backend tracks entity changes to optimize network traffic
- Only changed data is sent to clients
- Spatial optimization using tile map system

## Game Types

### Race Mode

- Objective: Race to reach the portal
- Special Features: Checkpoints & finish portal

### Battle Mode

- Objective: Eliminate other players
- Variants: Last-man standing, time-based, etc.

## Performance Features

### Spatial Optimization

- Tile map system for grid-based spatial partitioning
- Bounding box culling for visible entities only
- Change tracking for efficient synchronization

### Network Optimization

- Delta updates sending only changed state
- WebSocket payload compression
- Update frequency throttling based on network conditions

## Map System

Maps are defined using script-based configuration in `apps/server/src/game/Map.js`:

- Map scripts define dimensions and entity placement
- Spawn points configured for player starting positions
- Entities automatically added to physics world during loading

## Real-time Features

### WebSocket Communication

- Bidirectional client-server communication
- Event-based system for different game actions
- Optimized to reduce bandwidth usage

### Latency Handling

- Client prediction for responsive movement (WIP)
- Server reconciliation for accuracy
- Interpolation often utilized for smooth visual updates

For comprehensive system architecture diagrams and detailed class relationships, refer to the UML diagrams documentation.
