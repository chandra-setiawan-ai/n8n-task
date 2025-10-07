# MMX Consolidation Configuration

This directory contains configuration files for the MMX Consolidation project.

## Configuration Files

- `development.json` - Development environment configuration
- `production.json` - Production environment configuration
- `testing.json` - Testing environment configuration
- `defaults.json` - Default configuration values

## Environment Variables

The application supports the following environment variables:

- `NODE_ENV` - Environment (development, production, testing)
- `DEBUG` - Enable debug logging
- `PORT` - Server port (if applicable)
- `API_URL` - API endpoint URL

## Configuration Loading

Configuration is loaded in the following order:

1. Default configuration from `defaults.json`
2. Environment-specific configuration
3. Environment variables (override file configurations)

## Adding New Configuration

When adding new configuration options:

1. Add the default value to `defaults.json`
2. Add environment-specific overrides if needed
3. Document the new option in this README
4. Update the main application to use the new configuration