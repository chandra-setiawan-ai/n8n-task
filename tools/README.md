# MMX Consolidation Tools

This directory contains build tools, utilities, and scripts for the MMX Consolidation project.

## Available Tools

- `build/` - Build scripts and tools
- `dev/` - Development tools and utilities
- `deploy/` - Deployment scripts
- `lint/` - Linting tools and configurations
- `test/` - Test utilities and helpers

## Using Tools

Most tools can be run using npm scripts defined in the root `package.json`:

```bash
# Build the project
npm run build

# Start development server
npm run dev

# Run linting
npm run lint

# Run tests
npm run test
```

## Adding New Tools

When adding new tools:

1. Create a new directory for the tool
2. Add the tool script to the appropriate location
3. Update the root `package.json` with a new script
4. Document the tool in this README
5. Add any necessary dependencies

## Tool Guidelines

- Keep tools focused and single-purpose
- Include error handling and logging
- Make tools configurable via command-line arguments
- Document usage and configuration options
- Test tools before committing