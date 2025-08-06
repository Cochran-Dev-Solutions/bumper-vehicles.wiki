# Development Workflow

## Overview

This guide covers the basic workflow for contributing to the Bumper Vehicles project. Follow these steps to set up your development environment and make changes safely.

## Prerequisites

- Node.js (v18+)
- pnpm (v8+)
- MySQL (v8.0+)
- Git

## Setup

Follow the [Setup Guide](setup-guide.md) to configure your development environment.

## Basic Workflow

### 1. Create a Branch

```bash
# Create and switch to a new feature branch
git checkout -b feature/your-feature-name

# Or create a bugfix branch
git checkout -b bugfix/bug-description
```

### 2. Start Development Servers

```bash
# Start the backend server (in apps/server)
pnpm dev

# In another terminal, start the frontend you're working on (e.g.: in apps/web-client or apps/landing-page)
pnpm dev
```

The servers will auto-refresh when you make changes to the code.

### 3. Make Changes

- Edit files in your preferred editor
- Changes will automatically reload in the browser
- Test your changes as you go

### 4. Save Your Work

```bash
# Add all changes
git add .

# Commit with a descriptive message
git commit -m "feat: add user authentication system"
```

### 5. Push to Remote

```bash
# Push your branch to the remote repository
git push origin feature/your-feature-name
```

### 6. Create Pull Request

- Go to the GitHub repository
- Click "Compare & pull request" for your branch
- Fill out the pull request template
- Request review from project admins

## Branch Naming

Use descriptive branch names:

- `feature/user-authentication`
- `bugfix/login-validation`
- `hotfix/security-patch`

## Commit Messages

Use clear, descriptive commit messages:

- `feat: add user registration`
- `fix: resolve login error`
- `docs: update README`
- `refactor: optimize game rendering`
