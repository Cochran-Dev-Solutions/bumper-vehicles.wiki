# Event Management System 🎭

## Architecture Overview

The event management system provides a **state-driven UI architecture** that coordinates scene transitions, input handling, and rendering across the Bumper Vehicles client applications using p5.js for rendering.

## Core Components

### `/packages/client-logic/src/core/event-management/`

**SceneManager.js** - Central orchestrator for all scene operations

- Manages scene registration and transitions with loading operations
- Handles canvas attachment and scene lifecycle (setup, display, cleanup)
- Coordinates input delegation to current scene
- Maintains user authentication state and scene parameters
- Provides transition overlay system for smooth scene changes

**MouseManager.js** - Mouse input handling system

- Tracks mouse position, velocity, and action states (clicking, dragging, moving)
- Manages custom cursor shapes and cursor type changes
- Provides callback system for mouse events (onClick, onRelease, onDrag, onMove)
- Handles left/right click differentiation and double-click detection

**KeyManager.js** - Keyboard input handling system

- Registers action mappings (string labels to key codes)
- Tracks current key states and provides pressed() checks
- Manages key press/release callbacks for specific keys and generic events
- Singleton pattern for global keyboard state management

**Button.js** - Interactive UI component

- Handles button rendering with hover states
- Manages click detection and callback execution
- Provides customizable display functions and styling

**TimeManager.js** - Time and animation coordination

- Manages frame timing and animation loops
- Provides time-based utilities for scene transitions

**InputManager.js** - Base input management class

- Abstract base for MouseManager and KeyManager
- Provides event recording and current state tracking

### `/packages/client-logic/src/scene-tools/`

**map/** - Map scene utilities

- **Camera.js** - Map viewport management
- **MapCharacter.js** - Character rendering for map scene
- **Island.js** - Island/level rendering components

**garage/** - Garage scene utilities

- **GarageCharacter.js** - Character preview and customization rendering

## Scene Types

### Menu Scene (`apps/web-client/src/Scenes/menuScene.js`)

- Main navigation interface with Play, Login, Signup, Logout buttons
- User authentication state handling
- Scene transition management to other scenes

### Game Scene (`apps/web-client/src/Scenes/gameScene.js`)

- Real-time gameplay rendering with p5.js
- WebSocket connection management for multiplayer
- Player input handling and game state synchronization

### Garage Scene (`apps/web-client/src/Scenes/garageScene.js`)

- Vehicle customization and character selection
- Character preview system using GarageCharacter tools
- Stats display and upgrade management

### Map Scene (`apps/web-client/src/Scenes/mapScene.js`)

- Map selection and level browsing interface
- Grid-based map display with camera controls
- Level preview and selection system

### Authentication Scenes

- **Login Scene** (`loginScene.js`) - User login interface
- **Signup Scene** (`signupScene.js`) - User registration interface
- **Profile Scenes** (`privateProfileScene.js`, `publicProfileScene.js`) - User profile management

## Implementation

### Web Client (`apps/web-client/`)

- **Scenes/** - Individual scene implementations using p5.js
- **render-tools/** - Rendering utilities and components
- **main.js** - Application entry point with p5.js setup

### Mobile Client (`apps/mobile-client/`)

- **Not yet implemented** - Mobile-specific scene adaptations planned
- Will share core event management logic from client-logic package

## Event Flow

1. **Input Capture** - MouseManager and KeyManager capture user interactions
2. **Event Routing** - SceneManager delegates events to current scene
3. **Scene Processing** - Current scene processes events and updates state
4. **State Synchronization** - Global state updated through SceneManager
5. **Rendering** - Scene renders updated state using p5.js canvas
6. **Transition** - SceneManager handles scene switches with loading operations

## State Management

### Scene State

- Individual scene data and UI state
- Button states and interaction feedback
- Animation and transition states

### Global State

- User authentication and profile data
- Scene parameters and transition data
- Loading operation progress and state

## Performance Features

- **Loading Operations** - Asynchronous resource loading with progress tracking
- **Event Batching** - Efficient input processing through manager classes
- **Memory Management** - Automatic cleanup of scene resources
- **Canvas Optimization** - p5.js rendering optimization
- **State Caching** - User data and scene state persistence

## Design Patterns

- **Singleton Pattern** - KeyManager global instance
- **Observer Pattern** - Event callback system
- **Factory Pattern** - Scene creation and Button components
- **State Pattern** - Scene state management
- **Mediator Pattern** - SceneManager coordination

---

_The event management system provides a robust foundation for cross-platform UI/UX with efficient state management, smooth transitions, and comprehensive input handling using p5.js for rendering._
