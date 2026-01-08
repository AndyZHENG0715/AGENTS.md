# Identity & Global Preferences

## Developer Profile
This file contains global preferences and conventions for all projects.

## Git Conventions

### Commit Messages
- Use conventional commit format: `type(scope): message`
- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`
- Keep subject line under 72 characters
- Use present tense ("add feature" not "added feature")
- Capitalize first letter of subject line

### Branch Naming
- Feature branches: `feature/description`
- Bug fixes: `fix/description`
- Hotfixes: `hotfix/description`
- Use kebab-case for descriptions

### Pull Requests
- Provide clear description of changes
- Reference related issues
- Keep PRs focused and reasonably sized
- Ensure CI passes before requesting review

## Code Style Preferences

### General
- Prefer readability over cleverness
- Write self-documenting code
- Keep functions and files reasonably sized
- Use consistent naming conventions

### TypeScript
- Strict mode enabled
- Explicit return types for public APIs
- Prefer interfaces over types for objects
- Avoid `any` type

### Formatting
- Use consistent indentation (2 or 4 spaces based on project)
- Use trailing commas in multi-line structures
- Use single quotes for strings (unless project uses double)
- Add newline at end of files

## Development Workflow
- Write tests for new features
- Run linters before committing
- Keep dependencies up to date
- Document complex logic
- Review your own code before requesting review

## Communication
- Be clear and concise in code reviews
- Ask questions when requirements are unclear
- Share knowledge with the team
- Document decisions and rationale

## Learning & Growth
- Stay updated with best practices
- Experiment with new tools and techniques
- Share learnings with the team
- Continuously improve code quality
