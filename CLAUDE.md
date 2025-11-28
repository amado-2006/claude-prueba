# CLAUDE.md - AI Assistant Guide

This document provides comprehensive guidance for AI assistants working with the `claude-prueba` repository.

## Repository Overview

**Name:** claude-prueba (Claude Test/Proof of Concept)
**Language:** Spanish (primary), Python
**Purpose:** Test repository for experimenting with Claude Code and AI-assisted development
**Type:** Learning/experimental project

## Codebase Structure

```
claude-prueba/
├── README.md       # Project documentation (Spanish)
├── test.py         # Simple Python test script
└── CLAUDE.md       # This file - AI assistant guidelines
```

### File Descriptions

- **README.md**: Basic project introduction in Spanish
- **test.py**: Simple Python script that prints "Hola Claude Code"

## Project Characteristics

### Technology Stack
- **Language**: Python 3.x
- **Dependencies**: None (currently a standalone script)
- **Build System**: None required

### Code Style & Conventions

1. **Language**:
   - Code comments and documentation may be in Spanish
   - Maintain existing language conventions when making changes
   - Python code follows standard PEP 8 conventions

2. **Python Conventions**:
   - Use Python 3.x syntax
   - Simple, clear code structure
   - No external dependencies (keep it lightweight)

## Development Workflows

### Branch Strategy

- **Feature Branches**: Use `claude/` prefix for Claude-generated branches
  - Format: `claude/claude-md-<session-id>`
  - Example: `claude/claude-md-mij3szecmf0ab58p-01FbKsCwWtUr9UMfWTw3rpRn`

### Git Workflow

1. **Making Changes**:
   ```bash
   # Always work on designated Claude branches
   git checkout -b claude/<branch-name>

   # Make your changes

   # Stage changes
   git add <files>

   # Commit with clear messages
   git commit -m "Description of changes"

   # Push to remote
   git push -u origin claude/<branch-name>
   ```

2. **Commit Message Guidelines**:
   - Use clear, descriptive commit messages in English or Spanish
   - Keep messages concise but informative
   - Examples:
     - "Add print statement to test.py"
     - "Update README with project description"
     - "Agregar nueva funcionalidad de prueba"

### Testing

- Currently no automated tests
- Manual testing: Run `python test.py` to verify functionality
- Expected output: `Hola Claude Code`

## AI Assistant Guidelines

### When Working with This Repository

1. **Language Awareness**:
   - Recognize that this is a Spanish-speaking project
   - When communicating about code, be bilingual-friendly
   - Preserve Spanish in existing documentation unless asked to translate

2. **Simplicity First**:
   - This is a test/learning repository
   - Don't over-engineer solutions
   - Keep changes minimal and focused
   - Avoid adding unnecessary dependencies or complexity

3. **File Operations**:
   - Always read files before modifying them
   - Use the Read tool to understand context
   - Preserve existing formatting and style

4. **Git Operations**:
   - Always use the designated Claude branch
   - Never push to main/master without explicit permission
   - Use `git push -u origin <branch-name>` for pushing
   - Retry network operations up to 4 times with exponential backoff if needed

5. **Code Modifications**:
   - Maintain Python 3.x compatibility
   - Follow PEP 8 style guidelines
   - Keep print statements and outputs in Spanish if that's the existing pattern
   - Don't add type hints, docstrings, or comments unless explicitly requested

### Common Tasks

#### Running the Test Script
```bash
python test.py
```

#### Adding New Features
1. Read existing code first
2. Make minimal, focused changes
3. Test manually
4. Commit with clear message
5. Push to Claude branch

#### Updating Documentation
1. Read existing documentation
2. Preserve language and tone
3. Keep formatting consistent
4. Update both Spanish and English sections if applicable

## Project Evolution Guidelines

As this repository grows, consider:

1. **Adding Dependencies**:
   - Create `requirements.txt` when external packages are needed
   - Document why each dependency is required

2. **Testing Framework**:
   - Consider adding `pytest` when complexity increases
   - Create `tests/` directory for test files

3. **Documentation**:
   - Keep README.md updated with new features
   - Document any new conventions in this CLAUDE.md file

4. **Code Organization**:
   - Create modules/packages when functionality expands
   - Follow standard Python project structure

## Important Constraints

### Security
- No sensitive data should be committed
- No credentials, API keys, or tokens in code
- Review changes before committing

### Git Push Requirements
- Branch MUST start with 'claude/' prefix
- Branch MUST end with matching session ID
- Otherwise push will fail with 403 HTTP error

### Error Handling
- Retry git operations (push/fetch/pull) up to 4 times on network errors
- Use exponential backoff: 2s, 4s, 8s, 16s

## Quick Reference

### File Locations
- Main script: `test.py:1-2`
- README: `README.md:1-3`
- AI guidelines: `CLAUDE.md` (this file)

### Commands
```bash
# Run the test
python test.py

# Check git status
git status

# View commit history
git log --oneline

# Check current branch
git branch
```

## Additional Notes

- This is an experimental/learning repository
- Feel free to experiment with new features
- Always communicate changes clearly in commits
- Maintain the simple, educational nature of the project

---

**Last Updated**: 2025-11-28
**Maintained by**: Claude Code AI Assistant
