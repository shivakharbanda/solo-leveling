# CLAUDE.md - AI Assistant Guide for Solo Leveling Repository

> **Last Updated:** 2025-12-09
> **Repository:** solo-leveling
> **Status:** Initial Setup

## Table of Contents

- [Repository Overview](#repository-overview)
- [Codebase Structure](#codebase-structure)
- [Development Workflow](#development-workflow)
- [Key Conventions](#key-conventions)
- [Common Tasks](#common-tasks)
- [Testing Guidelines](#testing-guidelines)
- [Code Style & Best Practices](#code-style--best-practices)
- [Frontend Design Guidelines](#frontend-design-guidelines)
- [Git Workflow](#git-workflow)
- [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Repository Overview

### Project Description
This repository is currently in initial setup phase. As the project develops, this section should be updated with:
- Project purpose and goals
- Tech stack and dependencies
- Architecture overview
- Key features and functionality

### Quick Start
```bash
# Clone the repository
git clone <repository-url>
cd solo-leveling

# Install dependencies (update as needed)
# npm install
# pip install -r requirements.txt
# etc.

# Run the project (update as needed)
# npm start
# python main.py
# etc.
```

---

## Codebase Structure

### Directory Layout
As the project develops, document the directory structure here:

```
solo-leveling/
├── src/              # Source code
├── tests/            # Test files
├── docs/             # Documentation
├── config/           # Configuration files
├── scripts/          # Utility scripts
└── README.md         # Project documentation
```

### Key Files and Directories
Document important files and their purposes:
- **Configuration Files**: package.json, requirements.txt, config files
- **Entry Points**: Main application files
- **Core Modules**: Primary functionality locations
- **Utilities**: Helper functions and utilities

---

## Development Workflow

### Setting Up Development Environment

1. **Prerequisites**
   - Document required software, versions, and tools
   - Environment variables and secrets
   - System dependencies

2. **Installation Steps**
   ```bash
   # Add specific installation commands
   ```

3. **Environment Configuration**
   - List environment variables
   - Configuration file setup
   - API keys and credentials

### Development Cycle

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/descriptive-name
   ```

2. **Make Changes**
   - Follow code style guidelines
   - Write tests for new functionality
   - Update documentation

3. **Testing**
   ```bash
   # Run tests before committing
   # npm test
   # pytest
   ```

4. **Commit and Push**
   ```bash
   git add .
   git commit -m "descriptive commit message"
   git push -u origin feature/descriptive-name
   ```

5. **Create Pull Request**
   - Provide clear description
   - Reference related issues
   - Request appropriate reviewers

---

## Key Conventions

### Naming Conventions

- **Files**: Use kebab-case for file names (e.g., `user-service.js`)
- **Functions**: Use camelCase (e.g., `getUserById`)
- **Classes**: Use PascalCase (e.g., `UserController`)
- **Constants**: Use UPPER_SNAKE_CASE (e.g., `MAX_RETRY_COUNT`)
- **Variables**: Use camelCase (e.g., `userName`)

### Code Organization

- **Separation of Concerns**: Keep logic separated by responsibility
- **DRY Principle**: Don't Repeat Yourself - extract common functionality
- **KISS Principle**: Keep It Simple, Stupid - avoid over-engineering
- **Single Responsibility**: Each function/class should have one clear purpose

### Documentation Standards

- **Inline Comments**: Explain "why" not "what" - code should be self-documenting
- **Function Documentation**: Document parameters, return values, and purpose
- **README Files**: Each major directory should have a README explaining its purpose
- **API Documentation**: Document all public APIs and endpoints

---

## Common Tasks

### Adding New Features

1. Create a feature branch from main
2. Implement the feature with tests
3. Update relevant documentation
4. Submit pull request for review

### Bug Fixes

1. Create a bugfix branch (e.g., `bugfix/issue-description`)
2. Write a test that reproduces the bug
3. Fix the bug
4. Ensure all tests pass
5. Submit pull request with issue reference

### Refactoring

1. Ensure comprehensive test coverage exists
2. Make incremental changes
3. Run tests after each change
4. Document architectural decisions
5. Update relevant documentation

### Adding Dependencies

1. Evaluate necessity and maintenance status
2. Check license compatibility
3. Add to appropriate dependency file
4. Document usage and configuration
5. Update installation instructions

---

## Testing Guidelines

### Test Structure

```
tests/
├── unit/           # Unit tests for individual functions/classes
├── integration/    # Integration tests for module interactions
├── e2e/            # End-to-end tests for full workflows
└── fixtures/       # Test data and fixtures
```

### Testing Best Practices

- **Coverage**: Aim for high test coverage (80%+ recommended)
- **Test Isolation**: Tests should be independent and runnable in any order
- **Clear Naming**: Test names should describe what they test
- **Arrange-Act-Assert**: Follow AAA pattern in test structure
- **Mock External Dependencies**: Use mocks/stubs for external services

### Running Tests

```bash
# Run all tests
# npm test
# pytest

# Run specific test file
# npm test path/to/test.js
# pytest tests/test_specific.py

# Run with coverage
# npm test -- --coverage
# pytest --cov
```

---

## Code Style & Best Practices

### General Principles

1. **Readability First**: Code is read more often than written
2. **Explicit Over Implicit**: Be clear about intentions
3. **Error Handling**: Handle errors gracefully with clear messages
4. **Security**: Never commit secrets, validate inputs, follow security best practices
5. **Performance**: Optimize only when necessary, measure first

### Security Considerations

- **Never Commit Secrets**: Use environment variables or secret management
- **Input Validation**: Always validate and sanitize user inputs
- **Dependencies**: Keep dependencies updated, scan for vulnerabilities
- **Authentication/Authorization**: Implement proper access controls
- **Data Privacy**: Handle sensitive data appropriately

### Performance Guidelines

- **Avoid Premature Optimization**: Profile before optimizing
- **Database Queries**: Use indexes, avoid N+1 queries
- **Caching**: Implement caching for expensive operations
- **Async Operations**: Use async/await for I/O operations
- **Resource Management**: Close connections, free resources properly

---

## Frontend Design Guidelines

### Avoiding Generic "AI Slop" Aesthetics

When building user interfaces, AI assistants must avoid converging toward generic, "on distribution" outputs that create what users call the "AI slop" aesthetic. Instead, make creative, distinctive frontends that surprise and delight.

### Core Design Principles

#### 1. Typography

**Choose fonts that are beautiful, unique, and interesting.**

- **AVOID**: Generic fonts like Arial, Inter, Roboto, system fonts, and overused choices like Space Grotesk
- **PREFER**: Distinctive typefaces that elevate the frontend's aesthetics
- **VARY**: Don't reuse the same fonts across projects - each project deserves its own typographic identity
- **EXAMPLES OF INTERESTING CHOICES**:
  - Serif: Crimson Pro, Spectral, Merriweather, Lora, Cormorant
  - Sans-serif: DM Sans, Outfit, Manrope, Lexend, Satoshi, General Sans
  - Display: Archivo Black, Righteous, Bebas Neue, Bangers
  - Monospace: JetBrains Mono, Fira Code, Source Code Pro, IBM Plex Mono

```css
/* Example: Distinctive font pairing */
:root {
  --font-heading: 'Crimson Pro', serif;
  --font-body: 'Lexend', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
}
```

#### 2. Color & Theme

**Commit to a cohesive aesthetic. Dominant colors with sharp accents outperform timid, evenly-distributed palettes.**

- **USE CSS VARIABLES**: Maintain consistency throughout the application
- **AVOID**: Clichéd color schemes, particularly purple gradients on white backgrounds
- **VARY**: Alternate between light and dark themes across different projects
- **DRAW INSPIRATION FROM**: IDE themes, cultural aesthetics, nature, art movements
- **COMMIT TO A VIBE**: Don't be afraid of bold choices

```css
/* Example: Bold, cohesive dark theme inspired by Tokyo Night */
:root {
  --bg-primary: #1a1b26;
  --bg-secondary: #24283b;
  --accent-primary: #7aa2f7;
  --accent-secondary: #ff9e64;
  --text-primary: #c0caf5;
  --text-muted: #565f89;
  --highlight: #bb9af7;
}
```

```css
/* Example: Warm, earthy light theme */
:root {
  --bg-primary: #faf8f5;
  --bg-secondary: #e8e4df;
  --accent-primary: #d4693c;
  --accent-secondary: #6b8e23;
  --text-primary: #3d3d3d;
  --text-muted: #8a8a8a;
  --highlight: #f4a261;
}
```

#### 3. Motion & Animation

**Use animations for effects and micro-interactions that create delight.**

- **PRIORITIZE CSS-ONLY SOLUTIONS** for HTML projects
- **USE MOTION LIBRARIES** for React when available (Framer Motion, React Spring)
- **FOCUS ON HIGH-IMPACT MOMENTS**: One well-orchestrated page load with staggered reveals creates more delight than scattered micro-interactions
- **USE ANIMATION-DELAY**: Create choreographed sequences

```css
/* Example: Staggered fade-in animation */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.card {
  animation: fadeInUp 0.6s ease-out;
  animation-fill-mode: both;
}

.card:nth-child(1) { animation-delay: 0.1s; }
.card:nth-child(2) { animation-delay: 0.2s; }
.card:nth-child(3) { animation-delay: 0.3s; }
```

```jsx
// Example: Framer Motion orchestration
import { motion } from 'framer-motion';

const container = {
  hidden: { opacity: 0 },
  show: {
    opacity: 1,
    transition: {
      staggerChildren: 0.1
    }
  }
};

const item = {
  hidden: { opacity: 0, y: 20 },
  show: { opacity: 1, y: 0 }
};

export function CardGrid({ items }) {
  return (
    <motion.div
      variants={container}
      initial="hidden"
      animate="show"
      className="grid"
    >
      {items.map(item => (
        <motion.div key={item.id} variants={item}>
          {/* Card content */}
        </motion.div>
      ))}
    </motion.div>
  );
}
```

#### 4. Backgrounds

**Create atmosphere and depth rather than defaulting to solid colors.**

- **LAYER CSS GRADIENTS**: Build complex, interesting backgrounds
- **USE GEOMETRIC PATTERNS**: Add subtle texture and visual interest
- **ADD CONTEXTUAL EFFECTS**: Match the overall aesthetic
- **CREATE DEPTH**: Use shadows, overlays, and layering

```css
/* Example: Layered gradient background with texture */
.hero {
  background:
    linear-gradient(135deg, rgba(255, 107, 107, 0.1) 0%, transparent 50%),
    linear-gradient(45deg, rgba(78, 205, 196, 0.1) 0%, transparent 50%),
    radial-gradient(circle at 20% 80%, rgba(255, 159, 100, 0.2) 0%, transparent 50%),
    linear-gradient(180deg, #0a0e27 0%, #1a1f3a 100%);
}

/* Example: Animated gradient mesh */
.background {
  background: linear-gradient(-45deg, #ee7752, #e73c7e, #23a6d5, #23d5ab);
  background-size: 400% 400%;
  animation: gradientShift 15s ease infinite;
}

@keyframes gradientShift {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

/* Example: Subtle dot pattern */
.card {
  background-color: var(--bg-secondary);
  background-image: radial-gradient(circle, rgba(255, 255, 255, 0.1) 1px, transparent 1px);
  background-size: 20px 20px;
}
```

### What to Avoid

**DO NOT create generic AI-generated aesthetics:**

1. **Overused Font Families**
   - ❌ Inter, Roboto, Arial, system fonts
   - ❌ Space Grotesk (heavily overused)
   - ❌ Same fonts across different projects

2. **Clichéd Color Schemes**
   - ❌ Purple gradients on white backgrounds
   - ❌ Generic blue (#3B82F6) everywhere
   - ❌ Safe, corporate color palettes
   - ❌ Timid, evenly-distributed colors

3. **Predictable Layouts**
   - ❌ Centered hero with gradient background
   - ❌ Three-column feature grid
   - ❌ Cookie-cutter card designs
   - ❌ Generic sidebar layouts

4. **Cookie-Cutter Components**
   - ❌ Standard Material-UI/Bootstrap components without customization
   - ❌ Default component library themes
   - ❌ Lack of context-specific character

### Design Process

1. **Understand Context**: What is this project about? What mood should it convey?
2. **Choose a Direction**: Commit to a specific aesthetic (cyberpunk, brutalist, neo-classical, etc.)
3. **Select Distinctive Typography**: Choose fonts that haven't been overused
4. **Build a Cohesive Palette**: Create a color system with personality
5. **Add Motion Thoughtfully**: Choreograph meaningful animations
6. **Layer Visual Interest**: Use backgrounds, textures, and depth
7. **Be Unexpected**: Make choices that feel genuinely designed for the context

### Examples of Distinctive Aesthetics

#### Brutalist / Neo-Brutalist
```css
:root {
  --font-heading: 'Space Mono', monospace;
  --font-body: 'IBM Plex Sans', sans-serif;
  --bg: #ffffff;
  --fg: #000000;
  --accent: #ff0000;
  --border: 3px solid black;
}

.card {
  border: var(--border);
  box-shadow: 8px 8px 0 rgba(0, 0, 0, 1);
  background: var(--bg);
}
```

#### Warm Analog
```css
:root {
  --font-heading: 'Crimson Pro', serif;
  --font-body: 'Lora', serif;
  --bg: #f5e6d3;
  --paper: #fff8e7;
  --ink: #2b2b2b;
  --accent: #c1502e;
  --highlight: #f4a261;
}

.page {
  background: linear-gradient(180deg, #f5e6d3 0%, #e8d5b7 100%);
  background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23c1502e' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
}
```

#### Cyber / Tech Noir
```css
:root {
  --font-heading: 'Orbitron', sans-serif;
  --font-body: 'Exo 2', sans-serif;
  --bg: #0a0e27;
  --surface: #1a1f3a;
  --primary: #00ffff;
  --secondary: #ff00ff;
  --accent: #ffff00;
}

.element {
  background: var(--surface);
  border: 1px solid var(--primary);
  box-shadow:
    0 0 10px rgba(0, 255, 255, 0.3),
    inset 0 0 10px rgba(0, 255, 255, 0.1);
  animation: flicker 3s infinite alternate;
}

@keyframes flicker {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.95; }
}
```

### Implementation Checklist

When building a new UI, ensure you:

- [ ] Have selected distinctive, context-appropriate fonts (not Inter/Roboto/Arial)
- [ ] Have created a cohesive color system with CSS variables
- [ ] Have committed to a specific aesthetic direction
- [ ] Have added thoughtful animations and micro-interactions
- [ ] Have created interesting backgrounds (not plain colors)
- [ ] Have avoided clichéd color schemes and layouts
- [ ] Have made unexpected, creative choices
- [ ] Have varied from previous projects (different fonts, colors, style)

### Remember

**Think outside the box!** Every project is an opportunity to create something distinctive and memorable. Don't settle for the first, most obvious choice. Push yourself to explore different aesthetics, fonts, colors, and layouts. The goal is to create interfaces that feel genuinely designed for their specific context, not generic templates that could apply to anything.

---

## Git Workflow

### Branch Strategy

- **main**: Production-ready code
- **develop**: Integration branch for features
- **feature/***: New features and enhancements
- **bugfix/***: Bug fixes
- **hotfix/***: Urgent production fixes
- **release/***: Release preparation

### Commit Message Format

```
type(scope): subject

body

footer
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Example:**
```
feat(auth): add JWT authentication

Implement JWT-based authentication for API endpoints.
Includes token generation, validation, and refresh logic.

Closes #123
```

### Pull Request Guidelines

1. **Clear Title**: Describe what the PR does
2. **Description**: Explain why and how
3. **Testing**: Describe how to test the changes
4. **Screenshots**: Include for UI changes
5. **Breaking Changes**: Clearly document any breaking changes
6. **Linked Issues**: Reference related issues

---

## AI Assistant Guidelines

### When Working on This Repository

#### 1. Understanding Before Changing
- **Always Read First**: Read files before suggesting modifications
- **Understand Context**: Use grep/glob to understand how code is used
- **Check Dependencies**: Understand what depends on code you're changing
- **Review Tests**: Check existing tests to understand expected behavior

#### 2. Making Changes
- **Minimal Changes**: Only change what's necessary for the task
- **Preserve Style**: Match existing code style and conventions
- **Update Tests**: Add/update tests for changed functionality
- **Update Documentation**: Keep documentation in sync with code changes

#### 3. Code Quality
- **Security First**: Never introduce vulnerabilities
- **Error Handling**: Add appropriate error handling
- **Edge Cases**: Consider and handle edge cases
- **Performance**: Don't introduce obvious performance issues

#### 4. Testing
- **Run Tests**: Always run tests before committing
- **Test Changes**: Ensure your changes work as expected
- **Test Coverage**: Add tests for new functionality
- **Integration**: Verify changes work with rest of system

#### 5. Communication
- **Explain Changes**: Clearly explain what you changed and why
- **Highlight Risks**: Point out potential issues or risks
- **Suggest Alternatives**: When applicable, suggest alternative approaches
- **Ask Questions**: Ask for clarification when requirements are unclear

#### 6. Git Operations
- **Meaningful Commits**: Write clear, descriptive commit messages
- **Atomic Commits**: Keep commits focused on single changes
- **Branch Naming**: Follow branch naming conventions
- **Push Carefully**: Verify branch name before pushing

### Common Pitfalls to Avoid

1. **Over-Engineering**: Don't add unnecessary complexity or "future-proofing"
2. **Scope Creep**: Stick to the requested changes, avoid unrelated refactoring
3. **Breaking Changes**: Be cautious about breaking existing functionality
4. **Skipping Tests**: Never skip running tests before committing
5. **Ignoring Errors**: Always check command outputs for errors
6. **Assuming Context**: Don't assume - read files and verify

### Effective Search Strategies

1. **Start Broad**: Use glob patterns to find relevant files
2. **Then Narrow**: Use grep to find specific implementations
3. **Check Usage**: Search for where functions/classes are used
4. **Review Tests**: Tests often show how code is meant to be used
5. **Check Imports**: Follow import chains to understand dependencies

### When to Use Tools

- **Glob**: Finding files by pattern (*.js, **/*.test.ts)
- **Grep**: Searching code content (function names, keywords)
- **Read**: Reading specific files completely
- **Edit**: Making targeted changes to files
- **Write**: Creating new files (use sparingly)
- **Bash**: Running commands, tests, builds
- **Task/Agent**: Complex multi-step tasks or thorough exploration

---

## Project-Specific Notes

### Current Status
- **Phase**: Initial repository setup
- **Next Steps**: Define project structure and tech stack

### Open Questions
- What is the primary technology stack?
- What is the target deployment environment?
- What are the key features to implement?

### Future Documentation Needs
As the project develops, expand these sections:
- API documentation
- Database schema
- Architecture diagrams
- Deployment procedures
- Monitoring and logging
- Troubleshooting guides

---

## Maintenance

### Keeping This Document Updated

This CLAUDE.md should be updated when:
- Project structure changes significantly
- New conventions are adopted
- Development workflow changes
- New tools or technologies are added
- Common issues or patterns emerge

### Review Schedule
- Review and update quarterly
- Update immediately for major changes
- Solicit feedback from team members
- Keep examples current and relevant

---

## Resources

### Documentation Links
- [Project README](./README.md)
- [Contributing Guidelines](./CONTRIBUTING.md) (when available)
- [Code of Conduct](./CODE_OF_CONDUCT.md) (when available)

### External Resources
- Add links to relevant documentation, tutorials, or resources
- Include links to dependency documentation
- Reference architectural patterns or design decisions

---

## Contact & Support

### Getting Help
- Check existing documentation first
- Search closed issues for similar problems
- Ask in project communication channels
- Create detailed issue reports when needed

### Contributing
- Follow the contribution guidelines
- Respect the code review process
- Be open to feedback and suggestions
- Help maintain documentation

---

*This document is a living guide and should evolve with the project. All contributors, human and AI, should help keep it accurate and useful.*
