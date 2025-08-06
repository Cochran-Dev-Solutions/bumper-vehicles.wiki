# API Documentation

## Overview

The Bumper Vehicles backend API is built with Fastify and provides RESTful endpoints for user management, authentication, newsletter subscriptions, and real-time game communication via WebSockets.

## Base URL

- **Development**: `http://localhost:3000`
- **Production**: `https://api.bumpervehicles.com`

## Authentication

The API uses secure HTTP-only cookies for session-based authentication. Sessions are created upon login and automatically managed by the browser.

## Implementation Overview

### Authentication System

The authentication system is implemented in the backend server with session management. User registration, login, logout, and profile management are handled through dedicated API endpoints.

### User Management

User profiles and account management functionality is available through the API, allowing users to view and update their information.

### Newsletter System

Email subscription functionality is implemented for marketing and communication purposes, with subscribe and unsubscribe capabilities.

### Payment Processing

PayPal integration is implemented for handling beta access payments and other transactions.

### Beta Testing

A dedicated beta testing system allows users to request access and verify credentials for early access to the game.

### Real-Time Communication

WebSocket implementation handles real-time game communication, enabling live multiplayer gameplay with instant updates.

## Error Handling

Standard error responses include success status and descriptive error messages:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email format"
  }
}
```

## Interactive Documentation

For complete API documentation with request/response examples, parameter descriptions, and interactive testing:

- `http://localhost:3000/documentation`

The Swagger documentation provides comprehensive endpoint specifications, request/response schemas, authentication requirements, and an interactive testing interface for all API endpoints.
