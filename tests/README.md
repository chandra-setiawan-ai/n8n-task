# MMX Consolidation Tests

This directory contains all test files for the MMX Consolidation project.

## Test Structure

- `unit/` - Unit tests for individual components
- `integration/` - Integration tests
- `e2e/` - End-to-end tests
- `fixtures/` - Test data and fixtures

## Running Tests

```bash
# Run all tests
npm test

# Run unit tests only
npm run test:unit

# Run integration tests only
npm run test:integration

# Run tests with coverage
npm run test:coverage
```

## Writing Tests

When writing tests:

1. Follow the existing naming conventions
2. Use descriptive test names
3. Include both positive and negative test cases
4. Mock external dependencies
5. Ensure tests are isolated and repeatable

## Test Configuration

Test configuration is managed in the root `jest.config.js` file.