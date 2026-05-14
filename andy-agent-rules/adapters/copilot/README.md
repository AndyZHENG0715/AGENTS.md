# GitHub Copilot Adapter

## Overview
This directory contains GitHub Copilot specific configuration and instructions.

## Setup

### For GitHub Copilot in VS Code
1. Ensure GitHub Copilot extension is installed
2. The instructions in `.github/copilot-instructions.md` will be automatically picked up by Copilot
3. Place this file in your repository root's `.github/` directory, or reference the rules from `andy-agent-rules/`

### For GitHub Copilot Chat
The Copilot Chat feature will use the instructions to provide context-aware suggestions and answers.

## Configuration File
- `.github/copilot-instructions.md` - Main instructions file for GitHub Copilot

## Usage
GitHub Copilot will automatically reference these instructions when:
- Providing code completions
- Answering questions in Copilot Chat
- Suggesting code improvements
- Generating new code

## Customization
You can customize the instructions by editing the `copilot-instructions.md` file to match your project's specific needs.

## Reference
The instructions reference the core rules from:
- `andy-agent-rules/core/langs/`
- `andy-agent-rules/core/frameworks/`
- `andy-agent-rules/core/patterns/`
- `andy-agent-rules/profiles/`
