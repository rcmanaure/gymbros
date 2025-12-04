# Copilot Instructions for NestJS Boilerplate

## Architecture Overview

This project uses **Hexagonal Architecture** (Ports & Adapters) to separate business logic from infrastructure:

- `domain/` - Pure business entities with no database dependencies
- `infrastructure/persistence/` - Database adapters (document/relational)
  - `document/` - MongoDB + Mongoose implementation
  - Contains: `entities/` (schemas), `mappers/` (domain ↔ persistence), `repositories/` (adapters)
- `[resource].repository.ts` - Port interface defining database operations
- DTOs use `class-validator` and `class-transformer` for validation and transformation

**Key principle**: Domain entities are database-agnostic. Mappers convert between database schemas and domain entities.

## Project Structure Patterns

### Module Organization
Each feature module follows this structure:
```
module-name/
├── domain/           # Business entities
├── dto/              # API request/response DTOs
├── infrastructure/
│   └── persistence/
│       ├── [port].repository.ts        # Interface
│       └── document/                   # MongoDB adapter
│           ├── entities/               # Mongoose schemas
│           ├── mappers/                # Domain ↔ Schema conversion
│           └── repositories/           # Implementation
├── module-name.controller.ts
├── module-name.service.ts
└── module-name.module.ts
```

### Module Selection
- Import persistence modules via variable: `const infrastructurePersistenceModule = DocumentUserPersistenceModule;`
- This allows easy switching between database implementations

## Critical Development Workflows

### Code Generation (Hygen)
**Always use generators** instead of manual scaffolding:

```bash
# Generate new resource with hexagonal architecture
npm run generate:resource:document -- --name ResourceName

# Add property to existing resource
npm run add:property:to-document
```

Templates are in `.hygen/` directory. Post-generation hooks auto-run `npm run lint -- --fix`.

### Database Operations (MongoDB)
```bash
# Run seeds
npm run seed:run:document

# Create new seed
npm run seed:create:document
```

Schemas use `@nestjs/mongoose`. Enable autopopulation where needed with `mongoose-autopopulate`.

### Testing
```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# E2E in Docker (isolated environment)
npm run test:e2e:document:docker
```

E2E tests use dedicated Docker setup (`docker-compose.document.test.yaml`).

## Repository Pattern

**Create specific methods, not generic ones**:

```typescript
// ❌ Don't do this
async find(condition: UniversalConditionInterface): Promise<User>

// ✅ Do this
async findByEmail(email: string): Promise<User>
async findByRoles(roles: string[]): Promise<User[]>
async findBySocialIdAndProvider({socialId, provider}): Promise<User>
```

Each repository method should have a single, clear responsibility.

## Authentication & Authorization

- JWT-based auth with refresh tokens
- Session management via `SessionService` and `SessionRepository`
- Supports multiple auth providers: email/password, Apple, Facebook, Google
- Role-based access control using `@Roles()` decorator and `RolesGuard`
- Password hashing with bcryptjs (salt rounds configurable)

Token secrets must be set in `.env` (generate with crypto.randomBytes).

## File Uploads

Three drivers: `local`, `s3`, `s3-presigned` (set via `FILE_DRIVER` env var)
- `/api/v1/files/upload` returns `FileType` entity with `id` and `path`
- Attach returned file entity to other entities (e.g., user photo)
- Use `FilesService` for file lookups by ID

## Configuration

- `@nestjs/config` with typed config objects (`AllConfigType`)
- Each module has its own config file (e.g., `auth/config/auth.config.ts`)
- Configs are globally registered in `app.module.ts`
- Access via `ConfigService<AllConfigType>` with type inference

## DTOs and Validation

- Use `@ApiProperty()` (required) or `@ApiPropertyOptional()` for Swagger docs
- Apply `class-validator` decorators: `@IsEmail()`, `@IsOptional()`, `@MinLength()`, etc.
- Use `@Transform()` from `class-transformer` for data transformation (e.g., lowercase emails)
- DTOs often use `@Type()` for nested object validation

## Internationalization

- Uses `nestjs-i18n` with `HeaderResolver`
- Translation files in `src/i18n/{language}/`
- Default fallback language configured in app config
- Access via `I18nService` in services

## Common Conventions

- Entity IDs are `number | string` (supports both DB types)
- Use `NullableType<T>` for possibly-null returns
- Soft deletes: entities have `deletedAt` field
- Timestamps: `createdAt`, `updatedAt` automatically managed
- Use `DeepPartial<T>` for update operations
- Enums for roles (`RoleEnum`) and statuses (`StatusEnum`)

## Development Commands

```bash
npm run start:dev          # Watch mode
npm run start:swc          # Fast builds with SWC
npm run lint               # ESLint check
npm run format             # Prettier format
```

## Notes on Dependencies

- Swagger UI automatically available at `/docs`
- Uses `passport` strategies for auth (JWT, Anonymous)
- Mail sending via `nodemailer` (configured via `MailService`)
- Docker compose files for different environments (dev, test, CI)
