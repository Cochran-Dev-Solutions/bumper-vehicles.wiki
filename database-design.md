# Database Design

## Overview

The Bumper Vehicles project uses a MySQL database with a well-structured design that supports user management, beta testing, and email marketing. The database layer is implemented as a shared package that provides Data Access Layer (DAL) abstractions and model definitions.

## Database Schema

### Core Tables

#### Users Table

- **Primary Key**: `id` (Auto-incrementing integer)
- **Unique Fields**: `username`, `email`
- **Required Fields**: `email`, `password`, `display_name`
- **Timestamps**: `created_at`, `updated_at`
- **Indexes**: `username`, `email`, `created_at`

#### Unverified Users Table

- **Primary Key**: `id` (Auto-incrementing integer)
- **Unique Fields**: `username`, `email`
- **Required Fields**: `username`, `email`, `password`, `verification_code`
- **Timestamps**: `created_at`, `expires_at`
- **Indexes**: `username`, `email`, `verification_code`, `expires_at`

#### Beta Testers Table

- **Primary Key**: `id` (Auto-incrementing integer)
- **Unique Fields**: `email`, `username` (nullable)
- **Required Fields**: `email`
- **Optional Fields**: `first_name`, `last_name`, `username`, `password_hash`
- **Default Fields**: `signup_source` (default: 'landing_page')
- **Timestamps**: `created_at`, `updated_at`
- **Indexes**: `email`, `username`, `created_at`

## Entity Relationship Diagram (ERD)

```
┌─────────────────┐         ┌─────────────────────┐         ┌─────────────────┐
│     Users       │         │  Unverified Users   │         │  Beta Testers   │
├─────────────────┤         ├─────────────────────┤         ├─────────────────┤
│ PK: id          │         │ PK: id              │         │ PK: id          │
│ username (UQ)   │         │ username (UQ)       │         │ email (UQ)      │
│ email (UQ)      │         │ email (UQ)          │         │ first_name      │
│ display_name    │         │ password            │         │ last_name       │
│ password        │         │ verification_code   │         │ username (UQ)   │
│ created_at      │         │ created_at          │         │ password_hash   │
│ updated_at      │         │ expires_at          │         │ signup_source   │
└─────────────────┘         └─────────────────────┘         │ created_at      │
                                                            │ updated_at      │
                                                            └─────────────────┘
```

## Data Relationships

### User Management Flow

1. **Registration**: New users start in `unverified_users` table
2. **Verification**: After email verification, users move to `users` table
3. **Beta Access**: End-users (not related to users table) can be added to `beta_testers` table

### Table Relationships

- **Users** ↔ **Unverified Users**: One-to-one relationship during registration process
- **Beta Testers**: Used for beta access
- **Unverified Users**: Temporary table for pending registrations

## Database Architecture

### Package Structure

```
packages/database/
├── dal/           # Data Access Layer
├── models/        # Data Models
└── index.js       # Main export
```

### Design Patterns

- **DAL Pattern**: Abstract database operations
- **Model Pattern**: Data validation and business logic
- **Connection Pooling**: Efficient database connections
- **Transaction Support**: ACID compliance for critical operations

## Security Considerations

### Data Protection

- **Password Hashing**: Secure password storage using bcrypt
- **Email Verification**: Required for account activation
- **Session Management**: Secure session handling
- **Access Control**: Role-based permissions

### Privacy Features

- **Data Encryption**: Sensitive data encrypted at rest
- **Audit Logging**: Track data access and changes
- **GDPR Compliance**: User data management capabilities

## Performance Optimization

### Indexing Strategy

- **Primary Keys**: Auto-incrementing IDs for all tables
- **Unique Indexes**: Email and username fields
- **Performance Indexes**: Created timestamps and frequently queried fields

### Query Optimization

- **Prepared Statements**: Prevent SQL injection and improve performance
- **Connection Pooling**: Efficient resource management
- **Transaction Management**: Optimize multi-table operations

## Backup and Recovery

### Backup Strategy

- **Automated Backups**: Daily database snapshots
- **Point-in-time Recovery**: Binary log-based recovery
- **Cloud Storage**: Secure backup storage in cloud

### Recovery Procedures

- **Full Restore**: Complete database restoration
- **Incremental Restore**: Recent changes only
- **Data Validation**: Post-recovery integrity checks

## Migration System

### Version Control

- **Schema Versioning**: Track database schema changes
- **Migration Scripts**: Automated schema updates
- **Rollback Support**: Ability to revert changes

### Deployment Strategy

- **Zero-downtime**: Online schema migrations
- **Data Integrity**: Validation during migrations
- **Testing**: Pre-production migration testing

This database design provides a robust foundation for the Bumper Vehicles application, with proper separation of concerns, security measures, and performance optimization strategies.
