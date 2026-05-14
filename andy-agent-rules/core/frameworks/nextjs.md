# Next.js Framework Rules

## Overview
This document contains Next.js-specific development guidelines and best practices.

## Project Structure
- Use the App Router (app directory) for new projects
- Organize by feature: group related components, hooks, and utilities together
- Keep server and client components clearly separated

## Server Components
- Use Server Components by default
- Add 'use client' directive only when necessary (for interactivity, hooks, browser APIs)
- Fetch data directly in Server Components

## Performance
- Optimize images using next/image
- Implement proper loading and error states
- Use dynamic imports for code splitting
- Leverage Next.js caching strategies

## Routing
- Use file-based routing conventions
- Implement proper metadata for SEO
- Use route handlers for API endpoints

## Best Practices
- Follow Next.js data fetching patterns
- Use environment variables properly
- Implement proper error boundaries
- Keep client-side JavaScript minimal
