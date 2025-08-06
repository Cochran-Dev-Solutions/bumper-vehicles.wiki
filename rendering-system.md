# Rendering System 🎨

## Overview

The rendering system in Bumper Vehicles provides visual representation of the game world using p5.js for 2D graphics. The system operates as a client-side component that receives state updates from the backend Game.js via WebSocket communication.

## Core Components

### Game Renderer (`packages/client-logic/src/core/rendering/GameRenderer.js`)

The main rendering component that:

- Receives game state updates from the backend via WebSocket
- Manages frontend actors that mirror backend entities
- Handles visual rendering using p5.js canvas
- Coordinates camera control and viewport management
- Manages UI overlay elements (lives, boost, power-ups)

### Actor System (`packages/client-logic/src/core/actors/`)

Frontend actors provide visual representation of backend entities:

- Each backend entity has a corresponding frontend actor
- Actors receive state updates and render themselves
- Supports different actor types: PlayerActor, BlockActor, PowerupActor, etc.
- Handles animations and visual effects

## State Synchronization

### Backend to Frontend Flow

1. **Backend Game.js** updates physics and game logic
2. **WebSocket** transmits state changes to clients
3. **GameRenderer** receives and processes state updates
4. **Actors** update their visual representation
5. **p5.js** renders the updated scene

### Change Tracking

The system optimizes network traffic by:

- Only sending changed entity data
- Using delta updates instead of full state
- Tracking new, changed, and removed actors
- Spatial optimization for large game worlds

## Integration Points

### With Backend Game.js

- Receives real-time state updates via WebSocket
- Maintains synchronization with server authority
- Handles player input and sends to server

### With Scene Management

- Integrates with SceneManager for UI transitions

### With Actor System

- Creates and manages actor instances
- Updates actor positions and states
- Handles actor lifecycle (creation, updates, removal)

## Performance Features

### Rendering Optimization

- Viewport culling for off-screen entities
- Batch rendering for similar objects
- Frame rate optimization and throttling

### Memory Management

- Actor pooling for frequently created objects
- Resource cleanup for removed entities
- Efficient state update processing

The rendering system provides smooth, responsive visual feedback while maintaining synchronization with the authoritative backend game state.
