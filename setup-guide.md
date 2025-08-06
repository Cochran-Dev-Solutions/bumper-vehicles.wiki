# Setup Guide 🚀

This comprehensive guide will walk you through setting up the Bumper Vehicles development environment, from prerequisites to running the application.

## 📋 Prerequisites

### Required Software

#### 1. Node.js & pnpm

- **Node.js**
  ```bash
  # Download latest version from https://nodejs.org/
  ```
- **pnpm** (v8 or higher)

  ```bash
  # Install pnpm globally
  npm install -g pnpm@latest

  # Verify installation
  pnpm --version
  ```

#### 2. MySQL Database

- **MySQL** (v8.0 or higher)

  ```bash
  # macOS (using Homebrew)
  brew install mysql
  brew services start mysql

  # Ubuntu/Debian
  sudo apt update
  sudo apt install mysql-server
  sudo systemctl start mysql

  # Windows
  # Download from https://dev.mysql.com/downloads/mysql/
  ```

#### 3. Git

- **Git** (latest version)

  ```bash
  # macOS
  brew install git

  # Ubuntu/Debian
  sudo apt install git

  # Windows
  # Download from https://git-scm.com/
  ```

#### 4. Code Editor

- **VS Code** OR **Cursor**
  - VS Code: Download from https://code.visualstudio.com/
  - Cursor: Download from https://cursor.sh/
  - Install recommended extensions:
    - ESLint
    - Prettier
    - JavaScript and TypeScript
    - React Developer Tools

## 🚀 Installation Steps

### Step 1: Clone the Repository

```bash
# Clone the repository
git clone https://github.com/Project-Squadron/bumper-vehicles.git
cd bumper-vehicles

# Verify the structure
ls -la
```

### Step 2: Install Dependencies

```bash
# Install all dependencies using pnpm workspaces
pnpm install

# This will install dependencies for:
# - Root workspace
# - apps/server
# - apps/landing-page
# - apps/web-client
# - apps/mobile-client
# - packages/client-logic
# - packages/database
# - packages/mailer
# - packages/payment
# - packages/redis
```

### Step 3: Database Setup

#### Create Database

```bash
# Connect to MySQL using the root account you created earlier
mysql -u root -p

# Create database
CREATE DATABASE bumper_vehicles;
```

#### Run Database Scripts

```bash
# Navigate to bumper_vehicles/packages/database/scripts
# e.g.: [your_file_path]\bumper-vehicles\packages\database\scripts>

# Connect to database
mysql -u root -p

# Run setup script
SOURCE main.sql
```

### Step 4: Create Environment Files (.env's)

#### Backend Environment (`apps/server/.env`)

```bash
# Copy example file
cp apps/server/env.example.development apps/server/.env

# Edit the file with your configuration
```

#### Frontend Environment (`apps/landing-page/.env`)

```bash
# Copy example file
cp apps/landing-page/env.example apps/landing-page/.env
```

#### Web Client Environment (`apps/web-client/.env`)

```bash
# Copy example file
cp apps/web-client/env.example apps/web-client/.env
```

### Step 5: Verify Installation

```bash
# Test database connection
cd apps/server
pnpm dev

# In another terminal, test the API
# You want status code 200 ("status":"healthy")
curl http://localhost:3000/health
```

## 🎮 Running the Application

### Development Mode

#### 1. Start the Backend Server

```bash
# Terminal 1: Start backend server
cd apps/server
pnpm dev

# Server should start on http://localhost:3000
# Swagger API documentation available at http://localhost:3000/documentation
```

#### 2. Start the Landing Page

```bash
# Terminal 2: Start landing page
cd apps/landing-page
pnpm dev

# Landing page should start on http://localhost:5174
```

#### 3. Start the Web Game Client

```bash
# Terminal 3: Start web game client
cd apps/web-client
pnpm dev

# Game client should start on http://localhost:5173
```

#### 4. Start Mobile Client (Optional)

```bash
# Coming soon!
```

## 🔧 Development Workflow

### Code Quality Tools

#### ESLint Configuration

The project uses ESLint for code quality:

```bash
# Run linting across all packages
pnpm lint

# Run linting for specific app
cd apps/server && pnpm lint
cd apps/landing-page && pnpm lint
cd apps/web-client && pnpm lint
```
