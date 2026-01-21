# CLAUDE.md - AI Assistant Guide

## Project Overview

**Repository**: Test_autofreie_Koe
**Purpose**: Testing and development related to car-free zone initiatives

This document provides essential information for AI assistants (like Claude) working with this codebase. It covers repository structure, development workflows, coding conventions, and best practices.

---

## Repository Structure

```
Test_autofreie_Koe/
├── .git/                 # Git version control
├── CLAUDE.md            # This file - AI assistant guide
├── README.md            # Project documentation (to be created)
├── src/                 # Source code (to be created)
├── tests/               # Test files (to be created)
├── docs/                # Documentation (to be created)
└── config/              # Configuration files (to be created)
```

**Note**: This is a new repository. The structure above represents the recommended organization as the project develops.

---

## Development Workflow

### Git Workflow

1. **Branch Naming Convention**
   - Feature branches: `feature/<descriptive-name>`
   - Bug fixes: `bugfix/<issue-description>`
   - Claude/AI branches: `claude/claude-md-<session-id>`
   - Hotfixes: `hotfix/<issue-description>`

2. **Commit Message Guidelines**
   - Use clear, descriptive commit messages
   - Start with a verb in imperative mood (Add, Fix, Update, Remove, Refactor)
   - Keep the first line under 72 characters
   - Add detailed description if needed after a blank line

   Example:
   ```
   Add user authentication module

   - Implement JWT-based authentication
   - Add login and logout endpoints
   - Include password hashing with bcrypt
   ```

3. **Push Protocol**
   - Always push to the designated branch
   - Use: `git push -u origin <branch-name>`
   - Retry on network failures with exponential backoff (2s, 4s, 8s, 16s)
   - Never force push to main/master without explicit permission

### Code Review Process

1. Create meaningful pull requests with clear descriptions
2. Include test results and validation steps
3. Reference related issues or tasks
4. Wait for review before merging to main branches

---

## Coding Conventions

### General Principles

1. **Simplicity Over Complexity**
   - Avoid over-engineering solutions
   - Only add features that are explicitly requested
   - Keep abstractions minimal - three similar lines are better than premature abstraction

2. **Security First**
   - Validate all user inputs at system boundaries
   - Avoid common vulnerabilities (XSS, SQL injection, command injection)
   - Use secure defaults and established security libraries

3. **Code Quality**
   - Write self-documenting code with clear variable/function names
   - Add comments only where logic isn't self-evident
   - Remove unused code completely (no commented-out code)
   - Avoid backwards-compatibility hacks unless necessary

### Language-Specific Guidelines

#### JavaScript/TypeScript
- Use modern ES6+ syntax
- Prefer `const` over `let`, avoid `var`
- Use async/await over raw promises
- Follow consistent naming: camelCase for variables/functions, PascalCase for classes

#### Python
- Follow PEP 8 style guidelines
- Use type hints where appropriate
- Prefer list comprehensions over map/filter
- Use f-strings for string formatting

#### General
- Maximum line length: 100-120 characters
- Use 2 or 4 spaces for indentation (be consistent)
- Always include proper error handling at system boundaries

---

## Testing Guidelines

### Test Structure
- Unit tests for individual functions/modules
- Integration tests for component interactions
- End-to-end tests for critical user flows

### Test Naming
- Describe what is being tested and expected outcome
- Format: `test_<function>_<scenario>_<expected_result>`
- Example: `test_login_with_invalid_credentials_returns_error`

### Test Coverage
- Aim for meaningful coverage, not just high percentages
- Focus on critical paths and edge cases
- Test failure modes, not just success cases

---

## AI Assistant Guidelines

### When Working on Issues/Tasks

1. **Understand Before Modifying**
   - Always read files before making changes
   - Understand existing patterns and conventions
   - Research the codebase to identify dependencies

2. **Plan and Track**
   - Use TodoWrite tool for complex multi-step tasks
   - Mark tasks in_progress before starting
   - Complete tasks immediately when finished
   - Keep only ONE task in_progress at a time

3. **Ask When Uncertain**
   - Use AskUserQuestion for clarification
   - Don't make assumptions about requirements
   - Validate technical decisions when multiple approaches exist

4. **Communication**
   - Be concise and clear
   - Reference code with `file_path:line_number` format
   - Provide context for decisions made
   - Avoid emojis unless explicitly requested

### Code Changes

1. **Making Changes**
   - Read existing code first
   - Only change what's necessary for the task
   - Don't refactor unrelated code
   - Don't add features beyond requirements

2. **Security Awareness**
   - Review changes for security vulnerabilities
   - Fix any security issues immediately
   - Validate inputs at system boundaries only
   - Don't add unnecessary validation for internal code

3. **Committing Changes**
   - Only commit when requested by user
   - Write clear commit messages following guidelines
   - Stage relevant files only
   - Don't commit secrets or credentials

### Tool Usage Best Practices

1. **File Operations**
   - Use Read tool instead of cat/head/tail
   - Use Edit tool instead of sed/awk
   - Use Write tool for new files
   - Prefer specialized tools over bash commands

2. **Search Operations**
   - Use Glob for file pattern matching
   - Use Grep for content search
   - Use Task tool with Explore agent for codebase exploration
   - Run independent searches in parallel

3. **Task Management**
   - Use Task tool for complex multi-step operations
   - Use appropriate agent types (Bash, Explore, Plan)
   - Provide clear, detailed prompts to agents
   - Trust agent outputs

---

## Project-Specific Guidelines

### Domain Context
This project focuses on car-free zone initiatives and testing. When working on features:

- Consider accessibility and usability
- Think about real-world applications
- Validate data accuracy and reliability
- Consider multilingual support (German/English)

### Key Considerations

1. **Data Privacy**
   - Handle location data responsibly
   - Follow GDPR guidelines if applicable
   - Don't expose sensitive user information

2. **Performance**
   - Optimize for real-time data processing if needed
   - Consider mobile device constraints
   - Minimize network requests

3. **Internationalization**
   - Support German and English languages
   - Use proper date/time formatting
   - Consider regional differences

---

## Common Commands

### Development
```bash
# Run tests
npm test          # or pytest, depending on stack

# Build project
npm run build     # or appropriate build command

# Lint code
npm run lint      # or flake8, eslint, etc.

# Format code
npm run format    # or prettier, black, etc.
```

### Git Operations
```bash
# Create and switch to feature branch
git checkout -b feature/my-feature

# Stage and commit changes
git add <files>
git commit -m "Clear description of changes"

# Push to remote
git push -u origin feature/my-feature

# Pull latest changes
git pull origin main
```

---

## Resources

### Documentation
- README.md - Project overview and setup instructions
- docs/ - Detailed documentation and guides
- Code comments - Inline documentation where needed

### External Resources
- [Project Repository](https://github.com/PitMR/Test_autofreie_Koe)
- Issue tracker for bugs and features
- Pull request discussions

---

## Changelog

### 2026-01-21
- Initial CLAUDE.md creation
- Established basic guidelines and structure
- Set up development workflow documentation

---

## Notes for AI Assistants

### Quick Reference Checklist

Before making changes:
- [ ] Read and understand existing code
- [ ] Create todo list for complex tasks
- [ ] Ask questions if requirements unclear

While making changes:
- [ ] Follow coding conventions
- [ ] Make minimal necessary changes
- [ ] Check for security vulnerabilities
- [ ] Test changes if possible

After making changes:
- [ ] Write clear commit messages
- [ ] Mark todos as completed
- [ ] Document significant decisions
- [ ] Verify all requirements met

### Common Pitfalls to Avoid

1. Don't make changes without reading files first
2. Don't add features beyond requirements
3. Don't refactor unrelated code
4. Don't commit without user request
5. Don't use bash echo for communication
6. Don't batch todo completions
7. Don't over-engineer solutions
8. Don't add unnecessary error handling
9. Don't create premature abstractions
10. Don't include emojis unless requested

---

*This document is living and should be updated as the project evolves and new conventions are established.*
