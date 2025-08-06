# System Architecture 🏗️

## 📁 Project Structure

```
bumper-vehicles/
├── apps/                   # Applications
│   ├── server/             # Backend API server
│   ├── landing-page/       # Marketing website
│   ├── web-client/         # Desktop game client
│   └── mobile-client/      # Mobile game client
├── packages/               # Shared packages
│   ├── client-logic/       # Cross-platform game logic
│   ├── database/           # Database abstraction layer
│   ├── mailer/             # Email service package
│   ├── payment/            # Payment processing package
│   └── redis/              # Redis utilities (future)
├── Media/                  # Centralized asset storage
├── scripts/                # Build and utility scripts
└── docs/                   # Documentation
```

## 🖥️ Applications

### Server (`apps/server/`)

- **Purpose**: Backend API server with game logic and WebSocket communication
- **Key Files**:
  - `server.js` - Main entry point
  - `routes/` - API route definitions
  - `controllers/` - Business logic for API routes
  - `src/game/` - Game engine components
  - `src/physics/` - Physics engine
  - `src/services/` - External service integrations

### Landing Page (`apps/landing-page/`)

- **Purpose**: Marketing website with user registration and community features
- **Key Files**:
  - `src/components/` - Reusable UI components
  - `src/pages/` - Page components
  - `src/hooks/` - Custom React hooks

### Web Client (`apps/web-client/`)

- **Purpose**: Desktop game client using p5.js for canvas rendering
- **Key Files**:
  - `src/Scenes/` - Game scene components
  - `src/render-tools/` - p5.js rendering utilities
  - `public/Images/` - Game assets

### Mobile Client (`apps/mobile-client/`)

- **Purpose**: Mobile game client using React Native and Skia
- **Key Files**:
  - `App.jsx` - Main application component
  - `assets/` - Mobile-specific assets
  - `android/` - Android configuration
  - `ios/` - iOS configuration

## 📦 Shared Packages

### Client Logic (`packages/client-logic/`)

- **Purpose**: Cross-platform game logic shared between web and mobile
- **Key Files**:
  - `src/core/actors/` - Game object actors
  - `src/core/camera/` - Camera system
  - `src/core/event-management/` - Input handling
  - `src/core/rendering/` - Rendering system
  - `src/networking/` - Network communication

### Database (`packages/database/`)

- **Purpose**: Database abstraction layer with Data Access Layer pattern
- **Key Files**:
  - `index.js` - Main database connection
  - `dal/` - Data Access Layer
  - `models/` - Data structure definitions
  - `scripts/` - Database scripts

### Mailer (`packages/mailer/`)

- **Purpose**: Email service package for verification and marketing
- **Key Files**:
  - `index.js` - Package entry point
  - `nodemailer.js` - Nodemailer service class

### Payment (`packages/payment/`)

- **Purpose**: Payment processing package for PayPal integration
- **Key Files**:
  - `index.js` - Package entry point
  - `paypal.js` - PayPal service class

### Redis (`packages/redis/`)

- **Purpose**: Redis utilities for caching and real-time features (future)
- **Key Files**:
  - `index.js` - Main Redis connection
  - `client/` - Redis client utilities
  - `bloom/` - Bloom filter utilities
  - `graph/` - Graph data structures

## 🔄 Package Dependencies

- **Server** depends on: `@bumper-vehicles/database`, `@bumper-vehicles/mailer`, `@bumper-vehicles/payment`
- **Web Client** depends on: `client-logic`
- **Mobile Client** depends on: `client-logic` (future)
- **Landing Page** depends on: `@bumper-vehicles/mailer`
