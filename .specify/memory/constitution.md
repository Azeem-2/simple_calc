# Simple Calculator Constitution

## Core Principles

### I. Pure Functions
All calculator operations MUST be pure functions: given the same inputs, always return the same outputs with no side effects. Functions must be stateless, deterministic, and independently testable.

### II. Input Validation
All inputs MUST be validated before processing: reject non-numeric values, handle division by zero explicitly, and provide clear error messages. Never return undefined or null results.

### III. Test-First (NON-NEGOTIABLE)
TDD mandatory: Tests written → User approved → Tests fail → Then implement. Red-Green-Refactor cycle strictly enforced. Each operation must have comprehensive test coverage including edge cases.

### IV. Single Responsibility
Each module/function has ONE responsibility: separate input parsing, calculation logic, and result formatting. No mixed concerns in a single function.

### V. Simple Interface
Expose a clean, minimal API: add, subtract, multiply, divide functions accepting numbers and returning numbers. No complex configuration or options.

## Implementation Constraints

### Technology Stack
- Language: JavaScript/TypeScript (Node.js environment)
- Testing: Jest framework
- No external dependencies for core operations
- Build tool: npm scripts

### Code Standards
- ES6+ syntax with explicit function declarations
- JSDoc comments for all public functions
- Maximum function length: 10 lines
- No nested ternary operators
- Prefer readability over cleverness

## Development Workflow

### Quality Gates
- All tests must pass (100% coverage)
- Linter must report zero errors
- Code review required for all changes
- Automated tests run on every commit

### Versioning
- Semantic versioning (MAJOR.MINOR.PATCH)
- MAJOR: Breaking API changes
- MINOR: New functionality
- PATCH: Bug fixes only

## Governance

This constitution supersedes all other practices. Amendments require:
- Documentation of proposed changes
- Team approval via pull request review
- Migration plan for existing code
- Updated version number and amendment date

All PRs and reviews must verify compliance with these principles. Code complexity beyond simple operations must be explicitly justified and documented.

**Version**: 1.0.0 | **Ratified**: 2025-12-19 | **Last Amended**: 2025-12-19