# TypeScript Language Rules

## Overview
This document contains TypeScript-specific coding standards and best practices.

## Type Safety
- Always use strict mode
- Prefer `interface` over `type` for object definitions when possible
- Use explicit return types for public functions
- Avoid using `any` type; use `unknown` if type is truly unknown

## Naming Conventions
- Use PascalCase for types, interfaces, and classes
- Use camelCase for variables, functions, and methods
- Use UPPER_CASE for constants

## Best Practices
- Leverage TypeScript's type inference where it improves readability
- Use union types and type guards for handling multiple types
- Utilize TypeScript utility types (Partial, Required, Pick, Omit, etc.)
- Prefer `const` assertions for literal types
