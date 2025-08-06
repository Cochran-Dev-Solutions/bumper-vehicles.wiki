# Asset Management 🎨

## Overview

The asset management system provides centralized asset storage with automated synchronization across platforms. All game assets are stored in the `Media/` directory and automatically distributed to web and mobile clients.

## Media Directory Structure

### Central Asset Repository (`Media/`)

Assets are organized by category in the Media directory:

```
Media/
├── images/
│   ├── [Character]/          # Character sprites and animations
│   ├── [GameObjects]/        # Blocks, obstacles, interactive objects
│   ├── [UI]/                 # Button icons, HUD elements, menu assets
│   ├── [Maps]/               # Terrain elements, background assets
│   └── [Powerups]/           # Power-up sprites and effects
└── README.md                 # Asset documentation
```

## Asset Synchronization

### Synchronization Script (`scripts/update_images.js`)

The script automatically copies assets from Media to both client applications:

```bash
# Run synchronization
node scripts/update_images.js

# Or via package.json
pnpm sync-assets
```

**Target Directories:**

- `apps/web-client/public/Images/` - Web client assets
- `apps/mobile-client/assets/images/` - Mobile client assets

## Image Caching System

### Game Renderer Cache (`packages/client-logic/src/core/rendering/GameRenderer.js`)

The GameRenderer implements an image caching system:

- **Image Cache Map** - Stores loaded images by path
- **Loading Promises** - Prevents duplicate loading requests
- **Cache Lookup** - Returns cached images instantly
- **Memory Management** - Clears cache when needed

### Scene Manager Integration (`packages/client-logic/src/core/event-management/SceneManager.js`)

The SceneManager coordinates asset loading:

- **Load Operations Queue** - Queues image loading operations
- **Progress Tracking** - Monitors loading progress
- **Async Execution** - Loads images before scene transitions
- **Error Handling** - Manages failed asset loads

## Loading Workflow

### 1. Scene Initialization

SceneManager queues load operations for required assets

### 2. Asset Loading

GameRenderer loads images asynchronously and caches them

### 3. Cache Reference

Subsequent requests use cached images instead of reloading

## Performance Benefits

- **Single Load** - Images loaded once and cached
- **Instant Access** - Cached images available immediately
- **Memory Efficient** - Shared cache across scenes
- **Network Optimized** - Reduces redundant downloads

The asset management system ensures consistent asset distribution and efficient loading across all client platforms.
