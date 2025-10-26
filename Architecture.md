# Architecture

## Overview

cidrly is built with a clean, layered architecture that separates concerns and makes the codebase maintainable and testable.

## Technology Stack

- **Runtime**: Node.js 20+
- **Language**: TypeScript (strict mode)
- **UI Framework**: Ink v6 (React for CLI)
- **State Management**: Zustand with Immer
- **Validation**: Zod schemas
- **Testing**: Jest/Vitest
- **Build**: TypeScript compiler

## Architecture Layers

### 1. Core Layer (`src/core/`)

Business logic and domain models - pure TypeScript with no framework dependencies.

#### Components:

- **`calculators/`** - Subnet calculation algorithms, VLSM optimization
- **`models/`** - Network plan domain models (Subnet, NetworkPlan)
- **`validators/`** - Input validation functions (subnet names, VLAN IDs, IP addresses)

**Key Principles:**
- Pure functions where possible
- Immutable data structures
- Full unit test coverage

### 2. Infrastructure Layer (`src/infrastructure/`)

Platform-specific implementations and security.

#### Components:

- **`config/`** - Configuration and validation rules
- **`security/`** - Path validation, security utilities

**Security Features:**
- Path traversal protection
- Input sanitization
- File operation validation

### 3. Service Layer (`src/services/`)

Business operations that coordinate between layers.

#### Components:

- **`file.service.ts`** - File operations with security validation
- **`network-plan.service.ts`** - Network plan operations

**Responsibilities:**
- Coordinate between core and infrastructure
- Error handling and transformation
- Business transaction management

### 4. Repository Layer (`src/repositories/`)

Data persistence abstraction.

#### Components:

- **`network-plan.repository.ts`** - Interface for plan storage
- **`file-system.repository.ts`** - File system implementation

**Pattern:**
- Repository pattern for testability
- Interface-based design
- Easy to swap implementations

### 5. State Management Layer (`src/store/`)

Application state using Zustand with Immer.

#### Stores:

- **`planStore.ts`** - Network plan state and operations
- **`uiStore.ts`** - UI state (views, selection, notifications)
- **`createSelectors.ts`** - Auto-generated selectors

**State Pattern:**
- Immutable updates via Immer
- Derived state through selectors
- Action-based mutations

### 6. UI Layer (`src/components/`)

React components built with Ink.

#### Structure:

```
components/
├── dialogs/        # Modal dialogs (input, confirm, select)
├── layout/         # Header, Footer, Layout wrapper
├── views/          # Full-screen views (Dashboard, Welcome)
└── widgets/        # Reusable components (tables, pickers)
```

**UI Principles:**
- Component composition
- Props-based configuration
- Conditional rendering (no z-index layering)
- Keyboard-first interaction

### 7. Presentation Layer (`src/commands/`)

CLI command entry points using Pastel.

#### Commands:

- **`index.tsx`** - Default dashboard launcher
- **`dashboard.tsx`** - Explicit dashboard command
- **`create.tsx`** - Create network plan
- **`add.tsx`** - Add subnet
- **`calculate.tsx`** - Calculate plan
- **`view.tsx`** - View plan details
- **`save.tsx`** - Save plan
- **`load.tsx`** - Load plan

## Data Flow

### User Action Flow

```
User Input
  ↓
CLI Command / Keyboard Shortcut
  ↓
Component Event Handler
  ↓
Store Action (Zustand)
  ↓
Service Layer (optional)
  ↓
Core Business Logic
  ↓
Store Update (Immer)
  ↓
Component Re-render
```

### File Operations Flow

```
User Action
  ↓
Component Handler
  ↓
Repository Layer
  ↓
File Service (security validation)
  ↓
File System Operation
  ↓
Schema Validation (Zod)
  ↓
Store Update
```

## Key Design Patterns

### 1. Repository Pattern

Abstracts data access for testability:

```typescript
interface NetworkPlanRepository {
  save(plan: NetworkPlan, filename: string): Promise<string>;
  load(filepath: string): Promise<NetworkPlan>;
  list(): Promise<SavedPlanFile[]>;
}
```

### 2. Service Layer Pattern

Coordinates business operations:

```typescript
class FileService {
  async savePlan(plan: NetworkPlan, filename: string): Promise<string> {
    // Validation
    // Path security
    // File operations
    // Error handling
  }
}
```

### 3. Immutable State Updates

Using Zustand with Immer:

```typescript
set((state) => {
  state.plan.subnets.push(newSubnet); // Immer makes this immutable
});
```

### 4. Schema Validation

Using Zod for runtime type safety:

```typescript
const NetworkPlanSchema = z.object({
  name: z.string(),
  baseIp: z.string().regex(/^(\d{1,3}\.){3}\d{1,3}$/),
  subnets: z.array(SubnetSchema),
});
```

## Security Considerations

### Path Validation

All file paths go through security validation:

```typescript
validateSafePath(filepath);  // Checks for:
// - Directory traversal (..)
// - Absolute paths outside project
// - Null bytes
// - Special characters
```

### Input Validation

Multi-layer validation:

1. **UI Layer**: Immediate feedback with validation functions
2. **Service Layer**: Business rule validation
3. **Schema Layer**: Type and structure validation with Zod

## Testing Strategy

### Unit Tests

- **Core layer**: 100% coverage target
- **Services**: Mock dependencies
- **Validators**: Test all edge cases

### Integration Tests

- **File operations**: Test with temp directories
- **State management**: Test action sequences
- **Commands**: Test with mock I/O

### UI Tests

- **Snapshot tests**: Component rendering
- **Interaction tests**: Keyboard shortcuts

## Performance Considerations

### Rendering

- Ink re-renders on state changes
- Use `React.memo` for expensive components
- Optimize hook dependencies

### File Operations

- Plans cached in memory after loading
- Async operations for I/O
- Debounce frequent saves

## Build and Deployment

### Development

```bash
npm run dev      # tsx for fast development
```

### Production

```bash
npm run build:prod  # Optimized build
# Removes: source maps, declaration maps, comments
```

### Distribution

- **npm**: Published from built `dist/` directory
- **Homebrew**: Installs from npm tarball
- No build step needed for installation

## Future Architectural Considerations

### Planned Improvements

1. **Plugin System**: Allow custom validators and calculators
2. **Export Formats**: Multiple output formats (CSV, PDF, diagrams)
3. **API Mode**: HTTP API for programmatic access
4. **Cloud Sync**: Optional plan synchronization

### Non-Goals

- GUI application (CLI-focused)
- Real device configuration (planning tool only)
- Network monitoring (design phase only)

## Contributing to Architecture

When contributing architectural changes:

1. Maintain layer separation
2. Keep core logic framework-independent
3. Add tests for new patterns
4. Update this documentation
5. Discuss major changes in issues first

## Resources

- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Ink Documentation](https://github.com/vadimdemedes/ink)
- [Zustand Documentation](https://github.com/pmndrs/zustand)
- [Zod Documentation](https://zod.dev/)
