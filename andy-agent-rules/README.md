# Andy Agent Rules

A comprehensive collection of coding standards, best practices, and AI agent configurations for consistent, high-quality software development.

## Overview
This repository provides a structured approach to defining and maintaining coding standards that can be used across multiple projects and AI coding assistants.

## Directory Structure

### 📚 Core Rules
Located in `core/`, these contain fundamental coding standards:

- **`langs/`** - Language-specific rules
  - `typescript.md` - TypeScript coding standards
  
- **`frameworks/`** - Framework-specific guidelines
  - `nextjs.md` - Next.js development practices
  
- **`patterns/`** - General design patterns and principles
  - `clean-code.md` - Clean code principles

### 👤 Profiles
Located in `profiles/`, these define AI agent roles:

- `code-reviewer.md` - Code review agent configuration

### 🎯 Projects
Located in `projects/`, for project-specific custom rules (add as needed).

### 🔌 Adapters
Located in `adapters/`, these provide IDE/tool-specific configurations:

- **`cursor/`** - Cursor IDE configuration
  - `.cursorrules` - Cursor rules file
  
- **`copilot/`** - GitHub Copilot configuration
  - `.github/copilot-instructions.md` - Copilot instructions
  - `README.md` - Setup guide
  
- **`antigravity/`** - Google Gemini configuration
  - `GEMINI.md` - Gemini agent configuration

### 🆔 Identity
- `identity.md` - Global preferences and Git conventions

## Quick Start

### 1. For Cursor IDE
Copy `.cursorrules` to your project root:
```bash
cp andy-agent-rules/adapters/cursor/.cursorrules .cursorrules
```

### 2. For GitHub Copilot
Copy the instructions to your project's `.github/` directory:
```bash
mkdir -p .github
cp andy-agent-rules/adapters/copilot/.github/copilot-instructions.md .github/
```

### 3. For Google Gemini / Other AI
Reference the `adapters/antigravity/GEMINI.md` file when setting up your AI assistant.

## Usage

### Individual Developers
1. Review the core rules relevant to your tech stack
2. Configure your IDE/AI assistant using the appropriate adapter
3. Customize `identity.md` with your personal preferences

### Teams
1. Fork this repository
2. Customize rules to match your team's standards
3. Add project-specific rules in the `projects/` directory
4. Share the adapter configurations with your team

## Customization

### Adding New Languages
Create a new file in `core/langs/` following the pattern of existing language files.

### Adding New Frameworks
Create a new file in `core/frameworks/` with framework-specific guidelines.

### Project-Specific Rules
Add files to `projects/` directory for rules specific to individual projects.

### Adding New AI Adapters
Create a new directory under `adapters/` with configuration for your AI tool.

## Benefits

✅ **Consistency** - Maintain consistent code style across projects
✅ **Quality** - Enforce best practices and high standards
✅ **Efficiency** - AI assistants provide better suggestions
✅ **Onboarding** - New team members have clear guidelines
✅ **Scalability** - Easy to extend and customize

## Contributing
Feel free to submit issues or pull requests to improve these standards.

## License
This is a personal configuration repository. Feel free to fork and adapt for your own use.
