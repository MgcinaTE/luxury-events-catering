# Contributing to Luxury Events Catering

Thank you for your interest in contributing to the Luxury Events Catering project! This document provides guidelines and instructions for contributing.

## Code of Conduct

Be respectful, inclusive, and professional. Treat all contributors with courtesy and respect diverse perspectives.

---

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork:** `git clone https://github.com/{your-username}/luxury-events-catering.git`
3. **Add upstream:** `git remote add upstream https://github.com/MgcinaTE/luxury-events-catering.git`
4. **Follow the Development Guide** (see DEVELOPMENT_GUIDE.md)

---

## Development Workflow

### 1. Create a Feature Branch

```bash
git checkout main
git pull upstream main
git checkout -b feature/your-feature-name
# or: bugfix/issue-name, docs/update-name, etc.
```

Branch naming convention: `<type>/<description>`
- `feature/` - New features
- `bugfix/` - Bug fixes
- `docs/` - Documentation updates
- `refactor/` - Code refactoring
- `test/` - Test additions
- `chore/` - Build, dependencies, tooling

### 2. Make Your Changes

Follow the [Code Standards](./CODE_STANDARDS.md):
- Use proper naming conventions
- Write clean, readable code
- Add JSDoc comments for complex logic
- Keep commits atomic and focused

### 3. Test Your Changes

```bash
# Run all tests
npm run test

# Run specific tests
npm run -w backend test -- EventService.test.ts
npm run -w frontend test -- EventForm.test.tsx

# Check linting
npm run lint

# Check formatting
npm run format:check

# Type checking
npm run type-check
```

### 4. Commit Your Changes

Follow commit message conventions:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Example:**
```
feat(events): add event search functionality

- Implement full-text search on event titles
- Add pagination support (25 items per page)
- Include sorting by date and relevance

Closes #123
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
```

**Commit Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `style:` Formatting (no logic change)
- `refactor:` Code refactoring
- `perf:` Performance improvements
- `test:` Test additions/updates
- `chore:` Build, dependencies, tooling

### 5. Keep Your Branch Updated

```bash
git fetch upstream
git rebase upstream/main
```

### 6. Push and Create Pull Request

```bash
git push origin feature/your-feature-name
```

Then create a pull request on GitHub:
- Use the PR template provided
- Link related issues
- Describe your changes clearly
- Include screenshots if UI changes

---

## Pull Request Guidelines

### PR Title
- Clear, descriptive title
- Start with type: `feat:`, `fix:`, `docs:`
- Example: `feat: add event filtering by date range`

### PR Description
Include:
- **What:** What problem does this solve?
- **Why:** Why is this change needed?
- **How:** How were the changes implemented?
- **Testing:** How was this tested?
- **Screenshots/Videos:** For UI changes

### PR Checklist

Before submitting, ensure:
- [ ] Tests added and all passing
- [ ] Code follows style guide (run `npm run format`)
- [ ] No linting errors (`npm run lint`)
- [ ] Type checking passes (`npm run type-check`)
- [ ] Documentation updated if needed
- [ ] No hardcoded secrets or sensitive data
- [ ] Commits follow convention
- [ ] No console.log statements left
- [ ] Branch is up-to-date with main

---

## Code Review Process

### For Authors
1. Create PR with clear description
2. Respond to reviewer feedback promptly
3. Commit changes (don't force push)
4. Re-request review after changes
5. Celebrate when merged! 🎉

### For Reviewers
1. Check code quality and logic
2. Verify tests are adequate
3. Look for security issues
4. Provide constructive feedback
5. Approve once satisfied

### Review Feedback
- Be respectful and constructive
- Ask questions to understand intent
- Suggest improvements clearly
- Approve once all concerns addressed

---

## Adding New Features

### Frontend Feature Checklist

- [ ] Component created in `src/components/`
- [ ] Types defined in `src/types/`
- [ ] Service/hook created if needed
- [ ] Tests written for component
- [ ] Props documented with JSDoc
- [ ] Responsive design tested
- [ ] Accessibility (a11y) verified
- [ ] Error states handled
- [ ] Loading states implemented
- [ ] Documentation updated

### Backend Feature Checklist

- [ ] Database migration created
- [ ] Model/entity defined
- [ ] Repository created
- [ ] Service logic implemented
- [ ] Routes/controllers added
- [ ] Input validators created
- [ ] Error handling implemented
- [ ] Tests written (unit + integration)
- [ ] API documentation updated
- [ ] Performance tested

### Database Changes

Always include migrations:
```bash
npm run -w backend migrate:create "description"
```

New migrations go in `backend/migrations/` and must:
- Have unique timestamps
- Be idempotent (can run multiple times safely)
- Include rollback statements
- Follow SQL naming conventions

---

## Testing Requirements

### Coverage Goals
- **Unit Tests:** 80% minimum
- **Integration Tests:** Critical paths covered
- **E2E Tests:** Main user workflows

### Writing Tests

**Unit Test Example:**
```typescript
describe('calculatePrice', () => {
  it('should calculate correct price', () => {
    const result = calculatePrice(100, 2);
    expect(result).toBe(200);
  });

  it('should throw for invalid input', () => {
    expect(() => calculatePrice(-1, 2)).toThrow();
  });
});
```

**Component Test Example:**
```typescript
describe('EventCard', () => {
  it('should render event title', () => {
    const { getByText } = render(
      <EventCard event={mockEvent} onSelect={jest.fn()} />
    );
    expect(getByText('Wedding')).toBeInTheDocument();
  });
});
```

---

## Documentation Updates

When adding features, update:

1. **API Documentation** (`API_SPEC.md`)
   - Add new endpoints
   - Document request/response formats
   - Include error cases

2. **Database Schema** (`DATABASE_SCHEMA.md`)
   - Add new tables/fields
   - Update relationships
   - Include migration info

3. **Code Standards** (`CODE_STANDARDS.md`)
   - Add patterns if applicable

4. **Development Guide** (`DEVELOPMENT_GUIDE.md`)
   - Add setup instructions if needed
   - Document new scripts

---

## Performance Considerations

### Frontend
- Bundle size should not increase significantly
- Use React DevTools Profiler to check render performance
- Implement code splitting for large components
- Optimize images (use WebP format)

### Backend
- Run database EXPLAIN ANALYZE on new queries
- Ensure N+1 queries are avoided
- Add appropriate database indexes
- Use pagination for large datasets

### Monitoring
Run performance tests:
```bash
npm run test:performance
```

---

## Security Guidelines

### Before Merging

1. **No Secrets:** Ensure no API keys, passwords, or tokens in code
2. **Input Validation:** All user inputs validated and sanitized
3. **SQL Injection:** Use parameterized queries/ORM
4. **XSS Protection:** Properly escape/sanitize output
5. **Authentication:** Check auth middleware applied
6. **Dependencies:** Review new dependencies for vulnerabilities

### Dependency Updates

```bash
# Check for vulnerabilities
npm audit

# Update safely
npm update

# Audit fix (be careful)
npm audit fix
```

---

## Documentation Standards

### Code Comments

```typescript
// ✅ Good: Explain "why", not "what"
// Filter out inactive services to reduce processing overhead
const active = services.filter(s => s.active);

// ❌ Bad: Obvious comment
// Set active to filtered services
const active = services.filter(s => s.active);
```

### JSDoc/TypeDoc

```typescript
/**
 * Calculate the total price for an event
 * @param eventId - The event ID
 * @param services - Array of selected services
 * @returns Total price including tax
 * @throws ValidationError if inputs invalid
 * @example
 * const total = await calculateEventPrice('evt-123', services);
 */
```

### README Updates

- Clear setup instructions
- Usage examples
- Link to full documentation

---

## Bug Reports

### Before Reporting
- Check existing issues
- Test with latest main branch
- Gather reproduction steps

### Reporting Format
```markdown
## Description
Clear description of the bug

## Steps to Reproduce
1. Step one
2. Step two
3. Bug occurs

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- OS: macOS 14.1
- Node: 20.10.0
- Browser: Chrome 120
```

---

## Feature Requests

### Format
```markdown
## Description
Clear description of desired feature

## Motivation
Why is this needed?

## Proposed Implementation
How should this work? (optional)

## Alternatives
Other approaches? (optional)
```

---

## Release Process

Releases follow [Semantic Versioning](https://semver.org/):
- **MAJOR.MINOR.PATCH** (e.g., 1.2.3)
- MAJOR: Breaking changes
- MINOR: New features (backward compatible)
- PATCH: Bug fixes

### Release Steps (Maintainers)

1. Update version in package.json
2. Update CHANGELOG.md
3. Create git tag: `git tag -a v1.2.3 -m "Release 1.2.3"`
4. Push tag: `git push origin v1.2.3`
5. GitHub Actions deploys automatically

---

## Questions?

- 📖 Check [Documentation](./README.md)
- 🐛 Open an Issue
- 💬 Join Discussions
- 📧 Contact maintainers

---

## Recognition

Contributors are recognized in:
- Release notes
- Contributors list in README
- CONTRIBUTORS.md file

Thank you for contributing! 🙏
