# Architecture

## Overview

cidrly is built with a clean, layered architecture that separates concerns and makes the codebase maintainable and testable.

## Technology Stack

- **Runtime**: Node.js 24+ (LTS)
- **Language**: TypeScript (strict mode)
- **UI Framework**: Ink v6 (React for CLI)
- **State Management**: Zustand v5 with Immer
- **Validation**: Zod v4 schemas
- **Testing**: Jest v30 with ink-testing-library
- **Build**: TypeScript v5.9 compiler
- **Package Manager**: npm 10+

## Architecture Layers

### 1. Core Layer (`src/core/`)

Business logic and domain models - pure TypeScript with no framework dependencies.

#### Components:

- **`calculators/`** - Subnet calculation algorithms, VLSM optimization, overlap detection
  - `subnet-calculator.ts` - VLSM allocation and subnet sizing
  - `overlap-detector.ts` - IP range overlap validation (v0.3.2+)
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
- **`network-plan.service.ts`** - Network plan operations, overlap validation
- **`export.service.ts`** - Multi-format export with Strategy pattern (v0.3.0+)
- **`preferences.service.ts`** - User preferences management

**Export Service Architecture** (v0.3.0+):
- Strategy pattern with pluggable formatters
- Formatters: CSV, YAML, PDF
- Each formatter implements consistent interface
- Column preferences applied during export
- PDF generation with PDFKit library

**Responsibilities:**
- Coordinate between core and infrastructure
- Error handling and transformation
- Business transaction management
- Multi-format data serialization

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

**Current Status** (v0.3.3):
- 459 tests total
- 78% coverage
- All tests passing

### Unit Tests

- **Core layer**: 100% coverage target
  - Overlap detector: 23 tests for all overlap scenarios
  - Subnet calculator: Full VLSM algorithm coverage
  - Validators: All edge cases and reserved IP ranges
- **Services**: Mock dependencies
  - Network plan service with overlap integration
  - File operations with security validation
- **Validators**: Test all edge cases
  - Reserved IP ranges (RFC 5735, RFC 6890)
  - Multicast and broadcast validation
  - Private IP address detection

### Integration Tests

- **File operations**: Test with temp directories
- **State management**: Test action sequences
- **Commands**: Test with mock I/O
- **Workflows**: Complete user journeys (add → calculate → save → load)

### UI Tests

- **Component tests**: ink-testing-library for React components
  - InputDialog, ConfirmDialog rendering and interactions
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
