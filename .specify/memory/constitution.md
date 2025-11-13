<!--
Sync Impact Report
==================
Version Change: [INITIAL] → 1.0.0
Modified Principles: N/A (Initial creation)
Added Sections:
  - Core Principles (11 principles defined)
  - Technology Stack Constraints
  - Development Workflow
  - Governance
Removed Sections: N/A
Templates Status:
  - ✅ .specify/templates/plan-template.md (verified)
  - ✅ .specify/templates/spec-template.md (verified)
  - ✅ .specify/templates/tasks-template.md (verified)
  - ✅ .codebuddy/commands/speckit.constitution.md (verified)
  - ✅ .codebuddy/commands/speckit.plan.md (verified)
Follow-up TODOs: None
-->

# Moryn Constitution

## Core Principles

### I. Full-Stack Architecture

Moryn is a full-stack instant messaging application with clear separation between frontend and backend:

- **Frontend**: Vue.js (latest stable version) web application with Tailwind CSS for styling
- **Backend**: Go (latest stable version) services using go-kratos framework
- **Communication**: Backend exposes RPC interfaces (no HTTP APIs); frontend communicates via RPC or WebSocket
- **Multi-client support**: Backend MUST support multiple client types with maximum interface reusability
- Frontend implementation currently focuses on web platform only

**Rationale**: Clear architectural boundaries enable independent scaling, technology-specific optimizations, and parallel development while maintaining service flexibility for future client types.

### II. Chinese-First Documentation

All specification documents, code comments, and inline documentation MUST be written in Chinese:

- Spec documents (spec.md, plan.md, tasks.md, etc.) in Chinese
- Code comments in Chinese for both frontend and backend
- API/RPC interface documentation in Chinese
- Commit messages MUST be in English (enforced by commitlint)

**Rationale**: Chinese documentation improves team communication and reduces translation overhead while maintaining international Git standards with English commit messages.

### III. Modern Technology Stack (NON-NEGOTIABLE)

All technology choices MUST use the latest stable released versions:

- **Go**: Latest stable release with go-kratos framework
- **Vue.js**: Latest stable release (Vue 3.x)
- **Tailwind CSS**: Latest stable version for frontend styling
- **GORM Gen**: MUST use gorm-gen for ORM (not basic gorm)
- Technology versions MUST be documented in plan.md and kept current

**Rationale**: Latest versions provide security patches, performance improvements, and modern features. Explicitly using gorm-gen ensures type-safe database operations and code generation benefits.

### IV. Database Access via GORM Gen

All database interactions MUST use gorm-gen for type-safe, generated database access:

- No raw SQL queries without strong justification
- All models generated via gorm-gen code generation
- Database schema changes MUST trigger regeneration
- Type safety enforced at compile time
- Include gorm-gen commands in Makefile

**Rationale**: GORM Gen provides compile-time type safety, reduces boilerplate, prevents SQL injection, and improves maintainability through code generation.

### V. RPC-First Backend (NON-NEGOTIABLE)

Backend services MUST NOT provide HTTP REST APIs:

- All interfaces exposed as RPC endpoints (gRPC recommended)
- Frontend communicates via RPC or WebSocket only
- RPC interfaces MUST be documented with protoc-gen-openapi annotations using `github.com/google/gnostic/cmd/protoc-gen-openapi`
- Every RPC interface iteration MUST include update notes in comments
- Interface definitions MUST support multiple client types with maximum reuse

**Rationale**: RPC provides strong typing, efficient binary protocols, and better multi-client support. OpenAPI annotations ensure comprehensive API documentation. Update notes maintain clear evolution history.

### VI. Typed Enumerations (NON-NEGOTIABLE)

All enumerations MUST be properly defined as named types, never using raw numbers:

- **Backend**: Define enums in Protocol Buffers or Go const blocks with iota
- **Frontend**: Define enums as TypeScript/JavaScript objects or enums
- No magic numbers in code
- All enum values MUST have clear semantic names
- Shared enums MUST be defined in API contracts

**Rationale**: Named enums improve code readability, prevent magic number bugs, enable type checking, and make code self-documenting.

### VII. Git Workflow and Commit Standards

All Git operations MUST follow conventional commit standards:

- **Commitlint**: Enforces conventional commit format
- **Husky**: Pre-commit hooks for validation
- **Commitizen**: Interactive commit message creation support
- **Commit messages**: MUST be in English, not Chinese
- **Speckit iterations**: Each speckit modification MUST result in a Git commit for traceability
- Repository: `git@github.com:tbdrm/moryn.git`

**Rationale**: Standardized commits enable automated changelog generation, clear history, and improved collaboration. English commit messages maintain international Git standards.

### VIII. Kubernetes Deployment (NON-NEGOTIABLE)

Project MUST include complete deployment automation:

- **Platform**: Kubernetes (K8s) with Helm charts
- **One-click deployment**: Single command deploys entire stack
- **Components**: All services, databases, and dependencies
- Helm charts MUST be version controlled
- Environment-specific configurations via Helm values
- Deployment documentation in Chinese

**Rationale**: K8s provides production-grade orchestration, scaling, and resilience. Helm simplifies configuration management across environments. One-click deployment reduces operational errors.

### IX. Distributed System Design

Architecture MUST preserve distributed scalability:

- Services designed for horizontal scaling
- Stateless service design where possible
- Shared state via distributed data stores
- No assumptions about single-instance deployment
- Service discovery and load balancing support
- Database sharding and replication considerations

**Rationale**: Distributed design enables future growth, fault tolerance, and geographic distribution without architectural rewrites.

### X. Structured Logging with Zap

All logging MUST use Zap logger with unified standards:

- **Library**: `go.uber.org/zap` for backend logging
- **Log Levels**: Appropriate use of DEBUG, INFO, WARN, ERROR, FATAL
  - DEBUG: Detailed troubleshooting information
  - INFO: General informational messages about application progress
  - WARN: Warning messages for potentially harmful situations
  - ERROR: Error events that might still allow application to continue
  - FATAL: Severe errors that cause application termination
- **Structured fields**: All logs MUST use structured key-value pairs
- **Context propagation**: Request IDs and trace IDs in all logs
- **Log format**: JSON in production, console in development
- No `fmt.Println` or similar unstructured logging

**Rationale**: Zap provides high-performance structured logging. Consistent log levels enable effective monitoring, alerting, and troubleshooting. Structured logs are essential for distributed system observability.

### XI. Frontend Code Quality

Frontend code MUST adhere to modern quality standards:

- **Linting**: ESLint with Vue.js plugin and appropriate rule sets
- **Formatting**: Prettier with project-wide configuration
- **Style enforcement**: Pre-commit hooks for linting and formatting
- **Tailwind CSS**: Utility-first styling, no inline styles without justification
- All quality tools configured and enforced via Husky

**Rationale**: Consistent code style improves maintainability, reduces review friction, and catches common errors early. Tailwind CSS provides rapid, consistent UI development.

## Technology Stack Constraints

### Backend Requirements

- **Language**: Go (latest stable release)
- **Framework**: go-kratos for microservice architecture
- **ORM**: gorm-gen (NOT basic gorm) for type-safe database access
- **Logging**: Zap for structured logging
- **RPC**: Protocol Buffers with gRPC
- **API Documentation**: protoc-gen-openapi annotations
- **Build automation**: All build, generation, and compilation commands in Makefile

### Frontend Requirements

- **Framework**: Vue.js (latest stable, Vue 3.x)
- **Styling**: Tailwind CSS utility-first framework
- **Linting**: ESLint with Vue plugin
- **Formatting**: Prettier
- **Platform**: Web (current scope, extensible to other platforms)

### Development Tools

- **Version Control**: Git with conventional commits
- **Commit Tools**: Commitlint, Husky, Commitizen
- **Deployment**: Kubernetes + Helm
- **Repository**: `git@github.com:tbdrm/moryn.git`

### Constraints

- **Performance**: No specific performance requirements currently defined
- **Testing**: Test requirements defined per feature specification
- **Security**: Standard security practices, enhanced requirements per feature

## Development Workflow

### Makefile Requirements (NON-NEGOTIABLE)

All backend build and code generation commands MUST be encapsulated in Makefile:

- `make generate`: Run all code generators (GORM Gen, protobuf, etc.)
- `make build`: Compile all services
- `make proto`: Generate protobuf code and OpenAPI specs
- `make test`: Run all tests
- `make lint`: Run linters
- Clear target names and documentation
- No manual command execution required for common tasks

**Rationale**: Makefiles standardize development workflows, reduce onboarding friction, and prevent command execution errors.

### RPC Interface Evolution

Every RPC interface change MUST include:

1. Updated protobuf definitions
2. protoc-gen-openapi annotations reflecting API information
3. Changelog comments in proto file documenting:
   - What changed
   - Why it changed
   - Impact on existing clients
   - Migration guidance if breaking
4. Regenerated code via `make proto`
5. Updated integration tests

### Git Workflow

1. **Feature development**: Work on feature branch `###-feature-name`
2. **Speckit iterations**: After each speckit command (plan, tasks, implement), commit changes
3. **Commit format**: Conventional commits (enforced by commitlint)
   - `feat: add user authentication RPC`
   - `fix: resolve connection timeout in chat service`
   - `docs: update API documentation for message endpoints`
4. **Commit language**: English only (not Chinese)
5. **Commit tool**: Use commitizen for guided commit creation

### Quality Gates

Before any commit:

- ✅ Linting passes (backend and frontend)
- ✅ Formatting applied (Prettier for frontend)
- ✅ Tests pass (if feature includes tests)
- ✅ Build succeeds
- ✅ Commit message follows conventional format

Enforced via Husky pre-commit hooks.

## Governance

### Constitution Authority

This constitution supersedes all other development practices and guidelines. In case of conflict between this constitution and other documentation, the constitution takes precedence.

### Compliance Requirements

- **All code reviews** MUST verify compliance with constitutional principles
- **All feature specifications** MUST reference applicable constitutional constraints
- **All implementation plans** MUST include Constitution Check section validating compliance
- Violations MUST be justified in Complexity Tracking section of plan.md

### Amendment Process

1. **Proposal**: Document proposed changes with rationale
2. **Review**: Technical review of impact on existing codebase
3. **Version bump**: Follow semantic versioning
   - MAJOR: Backward incompatible changes, principle removals
   - MINOR: New principles, expanded guidance
   - PATCH: Clarifications, typo fixes
4. **Documentation**: Update constitution.md and Sync Impact Report
5. **Propagation**: Update all dependent templates and documentation
6. **Approval**: Commit with message: `docs: amend constitution to vX.Y.Z (description)`

### Template Synchronization

When constitution changes, the following MUST be reviewed and updated:

- `.specify/templates/plan-template.md` - Constitution Check section
- `.specify/templates/spec-template.md` - Requirements constraints
- `.specify/templates/tasks-template.md` - Task categorization
- `.codebuddy/commands/speckit.*.md` - Command workflows
- `.specify/templates/agent-file-template.md` - Runtime guidance

### Non-Negotiable Principles

Principles marked (NON-NEGOTIABLE) require explicit architectural review and approval to violate. Temporary violations MUST include:

- Clear justification in plan.md Complexity Tracking
- Migration plan to compliance
- Timeline for remediation
- Risk assessment

**Version**: 1.0.0 | **Ratified**: 2025-11-13 | **Last Amended**: 2025-11-13
