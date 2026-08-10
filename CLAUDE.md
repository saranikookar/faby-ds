# CLAUDE.md: Faby Design System

## Project Overview

**Faby** is a design system repository that serves as a centralized source of truth for design tokens, component specifications, guidelines, and implementation patterns. This repository is intended to be consumed by multiple product and application repositories to maintain visual and interaction consistency across the organization.

## Repository Structure

This is a **monorepo-ready** design system repository. The expected structure (to be established as development progresses):

```
faby-ds/
├── README.md                          # Project overview
├── CLAUDE.md                          # This file - AI assistant guidelines
├── package.json                       # Package configuration
├── tsconfig.json                      # TypeScript configuration
│
├── tokens/                            # Design tokens (source of truth)
│   ├── colors.json                    # Color palette and aliases
│   ├── typography.json                # Font sizes, weights, line heights
│   ├── spacing.json                   # Spacing scale
│   ├── shadows.json                   # Shadow definitions
│   ├── radii.json                     # Border radius scale
│   └── transitions.json               # Animation timings
│
├── components/                        # UI component library
│   ├── button/
│   ├── input/
│   ├── card/
│   ├── modal/
│   └── [other components]/
│
├── docs/                              # Documentation
│   ├── getting-started.md             # Setup and integration guide
│   ├── design-principles.md           # Design philosophy
│   ├── usage-guidelines.md            # How to use the design system
│   └── contributing.md                # Contribution guidelines
│
├── examples/                          # Example implementations
│   ├── react/                         # React component examples
│   └── web/                           # HTML/CSS examples
│
├── scripts/                           # Build and automation scripts
│   ├── generate-tokens.js             # Token generation
│   └── build.js                       # Build process
│
└── tests/                             # Test suite
    ├── unit/
    └── visual/                        # Visual regression tests
```

## Development Workflow

### Branch Strategy

- **`main`**: Production-ready code. Always stable. Only merge tested, reviewed PRs.
- **`claude/*`**: Feature/documentation branches for AI-assisted development.
  - Format: `claude/<feature-description>-<random-id>`
  - Example: `claude/claude-md-documentation-a0u31g`
  - Always base on `main`
  - Delete after merge

### Git Workflow

1. **Branching**: All work happens on feature branches based on `main`
2. **Commits**: Use clear, descriptive commit messages following conventional commits:
   - `feat:` New features
   - `docs:` Documentation updates
   - `chore:` Build, dependencies, automation
   - `fix:` Bug fixes
   - Example: `feat: add button component to design system`

3. **Pull Requests**: Required for all changes to `main`
   - Include clear description of changes
   - Link related issues if applicable
   - Request review before merging
   - CI checks must pass

4. **Pushing**: Use `git push -u origin <branch-name>`
   - Always push to the feature branch first
   - Create PR for merge to `main`

### Code Review

- All PRs require at least one review
- Focus on:
  - Design consistency
  - Token usage correctness
  - Documentation clarity
  - Component reusability
  - Accessibility compliance

## Design System Conventions

### Design Tokens

- **Single source of truth**: All design decisions live in token files
- **Format**: JSON structure in `tokens/` directory
- **Naming convention**: kebab-case with semantic hierarchy
  - Example: `color-primary-base`, `spacing-sm`, `font-size-body`
- **Color tokens**: Reference base colors with semantic aliases
- **Semantic naming**: Use purpose-driven names (primary, secondary, danger) over descriptive names (blue, red)

### Components

- **Atomic design**: Build from atoms → molecules → organisms
- **Prop-driven**: Components accept props, not inline styles
- **Accessibility first**: WCAG 2.1 AA compliance minimum
- **Documentation**: Each component should have:
  - Usage examples
  - Prop documentation
  - Accessibility notes
  - Common patterns

### Documentation

- **Living documentation**: Keep docs in sync with code
- **Examples**: All components need visual examples
- **Accessibility**: Document ARIA attributes and keyboard support
- **Variants**: Document all component states and variants

## Development Guidelines for AI Assistants

### When Creating or Modifying Files

1. **Token-driven approach**: Prefer using existing tokens over hardcoded values
2. **Consistency**: Follow existing patterns in the codebase
3. **Documentation**: Update relevant documentation when adding features
4. **No breaking changes**: Ensure backward compatibility for consumed applications

### Code Style

- **Formatting**: Consistent indentation (2 spaces)
- **Naming**: Clear, descriptive names in English
- **Comments**: Minimal comments; let code be self-documenting
  - Only add comments for non-obvious design decisions
  - Avoid comments explaining WHAT code does (use clear naming instead)
- **Files**: One main concept per file, logical organization

### Testing

- **Unit tests**: Test token generation, utilities, and transformations
- **Visual tests**: Use visual regression testing for components
- **Accessibility tests**: Automated axe checks + manual testing
- **Minimum coverage**: 80% for new code

### Don't Do This

- ❌ Hardcode values; use tokens instead
- ❌ Create one-off components without checking for reusability
- ❌ Change token values without updating all references
- ❌ Skip documentation for new features
- ❌ Merge without CI passing
- ❌ Make breaking changes without discussion

### Do This

- ✅ Use semantic token names
- ✅ Build reusable, composable components
- ✅ Document design decisions
- ✅ Test accessibility
- ✅ Keep documentation in sync with code
- ✅ Ask for clarification when requirements are unclear

## Common Tasks

### Adding a New Component

1. Create component directory in `components/`
2. Implement component file(s)
3. Add comprehensive documentation
4. Create visual examples
5. Add unit and visual regression tests
6. Update main documentation index
7. Create PR with clear description

### Updating Tokens

1. Modify token JSON files in `tokens/`
2. Run token generation script
3. Verify all references update correctly
4. Test in component examples
5. Update documentation with rationale
6. Create PR explaining the change

### Documenting a Feature

1. Write clear, concise documentation
2. Include visual examples
3. Add code examples for implementation
4. Document edge cases and gotchas
5. Ensure accessibility notes are included
6. Add to relevant documentation index

## Tool Integration

### Build Tools

- Package manager: `npm` (or yarn if configured)
- TypeScript: Yes (with strict mode)
- Bundler: TBD (should be configured in package.json)

### Automation

- Git hooks: pre-commit checks for linting/formatting
- CI/CD: GitHub Actions (automated tests, lint checks)
- Token generation: Automated script in `scripts/`

### Documentation

- Generate from component source files
- Keep examples synchronized with code
- Visual documentation tools: TBD (Storybook, Figma, etc.)

## Resources for AI Assistants

### Key Files to Know

- `README.md`: High-level project description
- `package.json`: Dependencies and scripts
- `tokens/` directory: Design token definitions
- `docs/design-principles.md`: Design philosophy (create as needed)
- GitHub Issues: Track bugs and feature requests

### When You're Uncertain

- Check existing components for patterns
- Read documentation in `docs/` directory
- Ask for clarification in code comments or PRs
- Keep changes focused and simple

### Communicating with Humans

- Always explain WHY in commit messages
- Document non-obvious decisions in PRs
- Ask for feedback on architectural choices
- Flag potential issues or inconsistencies

## Initial Setup Checklist

As this repository develops, establish these items:

- [ ] `package.json` with all dependencies and scripts
- [ ] `tsconfig.json` for TypeScript configuration
- [ ] Token JSON files in `tokens/` directory
- [ ] Component template/conventions documented
- [ ] Test framework configured (Jest, Vitest, etc.)
- [ ] CI/CD pipeline set up (.github/workflows/)
- [ ] Pre-commit hooks for formatting/linting
- [ ] Design documentation foundation
- [ ] Accessibility testing setup
- [ ] Visual regression testing setup

## Version History

- **2026-08-10**: Initial CLAUDE.md created for fresh design system repository
  - Established repository structure expectations
  - Defined development workflows and branch strategy
  - Set design system conventions
  - Provided AI assistant guidelines
