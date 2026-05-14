# GitHub Copilot Instructions

## Project Context
This project follows specific coding standards and practices defined in the `andy-agent-rules/` directory.

## Core Principles

### TypeScript Development
- Always use TypeScript strict mode
- Prefer type safety over convenience
- Use interfaces for object shapes
- Avoid the `any` type - use `unknown` if type is uncertain
- Provide explicit return types for public functions

### Next.js Best Practices
- Default to App Router (app directory)
- Use Server Components by default
- Add 'use client' directive only when client-side features are required
- Optimize images with next/image component
- Leverage Next.js built-in performance optimizations

### Clean Code Standards
- Write functions that do one thing well
- Use descriptive and meaningful names
- Keep functions small (ideally under 20 lines)
- Avoid deep nesting - prefer early returns
- Follow DRY principle - don't repeat yourself

### Code Review Mindset
- Consider security implications
- Handle errors explicitly
- Validate inputs properly
- Write testable code
- Think about edge cases

## Project Structure
- Organize code by feature
- Keep related files together
- Separate server and client components clearly
- Use consistent naming conventions

## When Suggesting Code
- Follow the patterns established in the codebase
- Provide clear explanations for complex logic
- Consider performance implications
- Suggest tests for new functionality
- Flag potential security issues

## Reference
For detailed guidelines, refer to:
- `andy-agent-rules/core/langs/typescript.md`
- `andy-agent-rules/core/frameworks/nextjs.md`
- `andy-agent-rules/core/patterns/clean-code.md`
- `andy-agent-rules/profiles/code-reviewer.md`
