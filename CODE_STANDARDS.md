# Luxury Events Catering - Code Standards & Guidelines

## 1. General Principles

- **Clean Code:** Readable, maintainable, and self-documenting
- **DRY:** Don't Repeat Yourself - extract common logic into reusable functions
- **SOLID Principles:** Apply throughout the codebase
- **Consistency:** Follow agreed-upon patterns across all modules
- **Testing:** Aim for 80%+ code coverage
- **Documentation:** Code should be well-documented with JSDoc/TypeDoc

---

## 2. Naming Conventions

### 2.1 Variables & Constants

```javascript
// ✅ Good: camelCase for variables
const userEmail = "user@example.com";
const eventDate = new Date();

// ✅ Good: UPPER_SNAKE_CASE for constants
const MAX_GUEST_COUNT = 500;
const DEFAULT_TIMEZONE = "UTC";
const API_BASE_URL = "https://api.example.com";

// ❌ Bad: avoid single letters except loop counters
const x = getUserName(); // unclear
for (let i = 0; i < items.length; i++) { /* OK */ }

// ❌ Bad: avoid Hungarian notation
const strUserName = "John"; // type is in the name
const blnIsActive = true;
```

### 2.2 Functions & Methods

```javascript
// ✅ Good: Verb + Noun pattern, camelCase
const getUserById = (id) => { /* ... */ }
const calculateEventPrice = (guests, services) => { /* ... */ }
const sendConfirmationEmail = (userId) => { /* ... */ }

// ✅ Good: Boolean functions start with "is", "has", "should"
const isEventValid = (event) => { /* ... */ }
const hasUserPaid = (booking) => { /* ... */ }
const shouldSendReminder = (event) => { /* ... */ }

// ❌ Bad: avoid generic names
const process(data) { /* ... */ }
const doSomething() { /* ... */ }
```

### 2.3 Classes & Types

```typescript
// ✅ Good: PascalCase for classes and interfaces
class UserService { /* ... */ }
interface EventPayload { /* ... */ }
type PaymentStatus = 'pending' | 'completed' | 'failed';

// ❌ Bad: lowercase class names
class userService { /* ... */ }
```

### 2.4 File & Folder Naming

```
src/
├── components/          # React components
│   ├── EventForm.tsx
│   ├── QuotationCard.tsx
│   └── AdminDashboard.tsx
├── pages/               # Page components (Next.js style)
│   ├── events.tsx
│   ├── admin.tsx
│   └── dashboard.tsx
├── services/            # Business logic
│   ├── EventService.ts
│   ├── PaymentService.ts
│   └── QuotationService.ts
├── models/              # Data models
│   ├── Event.ts
│   ├── User.ts
│   └── Booking.ts
├── utils/               # Utility functions
│   ├── dateHelpers.ts
│   ├── priceCalculator.ts
│   └── validators.ts
├── hooks/               # Custom React hooks
│   ├── useAuth.ts
│   ├── useEvents.ts
│   └── useFetch.ts
├── types/               # TypeScript types/interfaces
│   ├── index.ts
│   ├── api.ts
│   └── domain.ts
├── constants/           # Constants
│   ├── apiEndpoints.ts
│   └── config.ts
├── store/               # Redux/state management
│   ├── slices/
│   └── index.ts
└── tests/               # Test files
    ├── __mocks__/
    ├── EventService.test.ts
    └── utils.test.ts
```

---

## 3. Code Style

### 3.1 TypeScript/JavaScript

```typescript
// ✅ Good: Use const by default
const userName = "John";
let count = 0; // Only when reassignment is needed
// Avoid: var

// ✅ Good: Use arrow functions for conciseness
const getUser = (id: string) => {
  return users.find(u => u.id === id);
};

// ✅ Good: Use template literals
const message = `Hello, ${firstName} ${lastName}!`;

// ✅ Good: Destructuring for cleaner code
const { id, email, name } = user;
const [loading, setLoading] = useState(false);

// ✅ Good: Use optional chaining and nullish coalescing
const userName = user?.profile?.name ?? 'Guest';

// ❌ Bad: Callback hell
function getUser(id, callback) {
  fetchUser(id, function(err, user) {
    if (err) callback(err);
    else callback(null, user);
  });
}
```

### 3.2 Comment Guidelines

```typescript
// ✅ Good: Document complex logic
/**
 * Calculate event quotation based on guest count and selected services
 * @param event - The event details
 * @param services - Selected catering services
 * @returns Calculated quotation object with pricing breakdown
 */
const calculateQuotation = (event: Event, services: Service[]): Quotation => {
  // Complex calculation logic here
};

// ✅ Good: Explain "why", not "what"
// We filter inactive services first to avoid processing unnecessary items
const activeServices = services.filter(s => s.isActive);

// ❌ Bad: Obvious comments
const name = "John"; // Set name to John
const count = 0; // Initialize count

// ❌ Bad: Outdated comments
// TODO: Fix this bug (from 2024)
// HACK: This is temporary (never removed)
```

### 3.3 Formatting & Linting

- **Formatter:** Prettier (automatic code formatting)
- **Linter:** ESLint (code quality)
- **Max Line Length:** 100 characters
- **Indentation:** 2 spaces
- **Semicolons:** Required
- **Trailing Commas:** Always

```javascript
// .prettierrc
{
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "semi": true,
  "singleQuote": true,
  "trailingComma": "es5",
  "bracketSpacing": true,
  "arrowParens": "always"
}

// .eslintrc.js
{
  "extends": ["eslint:recommended"],
  "rules": {
    "no-unused-vars": "error",
    "no-console": "warn",
    "eqeqeq": "error",
    "no-var": "error"
  }
}
```

---

## 4. React/Vue Component Standards

### 4.1 Component Structure (React)

```typescript
import React, { useState, useEffect } from 'react';
import styles from './EventCard.module.css';

interface EventCardProps {
  event: Event;
  onSelect: (id: string) => void;
}

/**
 * EventCard - Displays a single event preview with key details
 */
export const EventCard: React.FC<EventCardProps> = ({ event, onSelect }) => {
  const [isExpanded, setIsExpanded] = useState(false);

  useEffect(() => {
    // Side effects here
  }, [event.id]);

  const handleClick = () => {
    onSelect(event.id);
  };

  return (
    <div className={styles.card} onClick={handleClick}>
      <h3>{event.title}</h3>
      <p>{event.date}</p>
      {isExpanded && <div>{event.description}</div>}
    </div>
  );
};

export default EventCard;
```

### 4.2 Custom Hooks

```typescript
// ✅ Good: Custom hook for event fetching
function useEvents(filters?: EventFilters) {
  const [events, setEvents] = useState<Event[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    const fetchEvents = async () => {
      setLoading(true);
      try {
        const data = await EventService.getEvents(filters);
        setEvents(data);
      } catch (err) {
        setError(err as Error);
      } finally {
        setLoading(false);
      }
    };

    fetchEvents();
  }, [filters]);

  return { events, loading, error };
}
```

### 4.3 Props Interface

```typescript
// ✅ Good: Clear, documented props
interface ButtonProps {
  /** Button text to display */
  label: string;
  /** Button type (primary, secondary, danger) */
  variant?: 'primary' | 'secondary' | 'danger';
  /** Click handler */
  onClick: () => void;
  /** Disable the button */
  disabled?: boolean;
  /** Button size */
  size?: 'sm' | 'md' | 'lg';
  /** CSS class names */
  className?: string;
}
```

---

## 5. API & Backend Standards

### 5.1 Error Handling

```typescript
// ✅ Good: Structured error responses
class ApiError extends Error {
  constructor(
    public statusCode: number,
    public errorCode: string,
    message: string,
  ) {
    super(message);
  }
}

// ✅ Good: Global error handler
app.use((err, req, res, next) => {
  if (err instanceof ApiError) {
    return res.status(err.statusCode).json({
      status: 'error',
      error: {
        code: err.errorCode,
        message: err.message,
      },
    });
  }

  res.status(500).json({
    status: 'error',
    error: {
      code: 'INTERNAL_SERVER_ERROR',
      message: 'An unexpected error occurred',
    },
  });
});
```

### 5.2 Route Structure

```typescript
// ✅ Good: Clear, RESTful routes
router.get('/events', eventController.list);
router.post('/events', eventController.create);
router.get('/events/:id', eventController.getById);
router.put('/events/:id', eventController.update);
router.delete('/events/:id', eventController.delete);

// ✅ Good: Use middleware for authentication
router.post('/events', authenticate, authorize('admin'), eventController.create);

// ✅ Good: Separate routes into files
// routes/events.ts
// routes/payments.ts
// routes/admin.ts
```

### 5.3 Middleware Pattern

```typescript
// ✅ Good: Express middleware for validation
const validateEventInput = (req, res, next) => {
  const { error } = validateEvent(req.body);
  if (error) {
    return res.status(400).json({ status: 'error', error: error.details });
  }
  next();
};

app.post('/events', validateEventInput, eventController.create);
```

---

## 6. Testing Standards

### 6.1 Unit Tests

```typescript
describe('EventService', () => {
  describe('calculatePrice', () => {
    it('should calculate correct price for single service', () => {
      const event: Event = { guestCount: 50, /* ... */ };
      const services = [{ basePrice: 100, pricePerPerson: 50 }];

      const result = EventService.calculatePrice(event, services);

      expect(result).toBe(3600); // 100 + (50 * 50) + 10% service charge
    });

    it('should apply discount for large events', () => {
      const event: Event = { guestCount: 200, /* ... */ };
      const services = [{ basePrice: 100, pricePerPerson: 50 }];

      const result = EventService.calculatePrice(event, services);

      expect(result).toBeLessThan(10600); // With 10% discount
    });

    it('should throw error for invalid input', () => {
      expect(() => {
        EventService.calculatePrice(null, []);
      }).toThrow(ValidationError);
    });
  });
});
```

### 6.2 Integration Tests

```typescript
describe('Event API', () => {
  it('should create event and return confirmation', async () => {
    const eventData = { title: 'Wedding', guestCount: 100, /* ... */ };

    const response = await request(app).post('/api/events').send(eventData);

    expect(response.status).toBe(201);
    expect(response.body.data.id).toBeDefined();
    expect(response.body.data.title).toBe('Wedding');
  });
});
```

### 6.3 Test Coverage Goals

- **Unit Tests:** 80%+ coverage
- **Integration Tests:** Cover all critical paths
- **E2E Tests:** Main user workflows (signup, booking, payment)
- **Performance Tests:** Load testing for critical endpoints

---

## 7. Database Standards

### 7.1 Naming Conventions

```sql
-- ✅ Good: Plural table names, snake_case
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  first_name VARCHAR(100),
  created_at TIMESTAMP DEFAULT NOW()
);

-- ✅ Good: Foreign key naming: table_id
ALTER TABLE events ADD COLUMN user_id UUID REFERENCES users(id);

-- ✅ Good: Index naming convention
CREATE INDEX idx_events_user_id ON events(user_id);
CREATE INDEX idx_quotations_status ON quotations(status);
```

### 7.2 Query Best Practices

```typescript
// ✅ Good: Use ORM (TypeORM/Prisma) to prevent SQL injection
const user = await userRepository.findOne({
  where: { email },
});

// ✅ Good: Use parameterized queries
const query = 'SELECT * FROM users WHERE id = $1';
const result = await db.query(query, [userId]);

// ✅ Good: Add database indexes for frequently queried fields
// ❌ Bad: String concatenation in queries
const query = `SELECT * FROM users WHERE email = '${email}'`; // SQL injection risk!
```

---

## 8. Git & Commit Standards

### 8.1 Commit Messages

```
✅ Good format:
<type>(<scope>): <subject>
<blank line>
<body>
<blank line>
<footer>

Example:
feat(events): add event search functionality

- Implement full-text search on event titles
- Add pagination support (25 items per page)
- Include sorting by date and relevance

Closes #123
```

### 8.2 Commit Types

- **feat:** New feature
- **fix:** Bug fix
- **docs:** Documentation changes
- **style:** Code style changes (formatting, missing semicolons)
- **refactor:** Code refactoring without feature changes
- **perf:** Performance improvements
- **test:** Adding or updating tests
- **chore:** Build, dependencies, tooling

### 8.3 Branch Naming

```
<type>/<description>

Examples:
feature/event-search
bugfix/payment-validation
docs/architecture-update
refactor/event-service
```

---

## 9. Security Standards

### 9.1 Input Validation

```typescript
// ✅ Good: Always validate user input
const createEvent = async (req, res) => {
  const { error, value } = validateEventInput(req.body);
  if (error) {
    return res.status(400).json({ status: 'error', error });
  }
  // Process validated value
};

// ❌ Bad: Trust user input
const event = await Event.create(req.body); // Dangerous!
```

### 9.2 Authentication & Authorization

```typescript
// ✅ Good: Check permissions before action
const updateEvent = async (req, res) => {
  const event = await Event.findById(req.params.id);

  if (event.userId !== req.user.id && req.user.role !== 'admin') {
    return res.status(403).json({ status: 'error' });
  }

  // Allow update
};
```

### 9.3 Secrets Management

```bash
# ✅ Good: Use environment variables
DATABASE_URL=postgresql://user:pass@localhost/db
JWT_SECRET=your-secret-key-here
STRIPE_API_KEY=sk_live_...

# ❌ Bad: Hardcoded secrets
const STRIPE_KEY = "sk_live_xxx"; // in code!
```

---

## 10. Documentation Standards

### 10.1 README Structure

```markdown
# Project Name

Brief description

## Table of Contents
- Getting Started
- Installation
- Usage
- Architecture
- API Documentation
- Testing
- Deployment
- Contributing

## Getting Started
Instructions to run locally

## Installation
Dependencies and setup

## API Documentation
Link to full API docs or embed key endpoints
```

### 10.2 JSDoc/TypeDoc

```typescript
/**
 * Sends a confirmation email to the user after booking
 * @param userId - The ID of the user who made the booking
 * @param bookingId - The ID of the booking
 * @returns Promise that resolves when email is sent
 * @throws MailServiceError if email sending fails
 * @example
 * await sendConfirmationEmail('user-123', 'booking-456');
 */
export const sendConfirmationEmail = (
  userId: string,
  bookingId: string,
): Promise<void> => {
  // Implementation
};
```

---

## 11. Performance Standards

### 11.1 Code Performance

- API response time: <200ms (95th percentile)
- Database queries: <50ms
- React component render: <16ms (60fps)
- Bundle size: <500KB (gzipped, excluding assets)

### 11.2 Best Practices

```typescript
// ✅ Good: Use pagination
const getEvents = async (page = 1, limit = 20) => {
  return Event.find().skip((page - 1) * limit).limit(limit);
};

// ✅ Good: Use database indexes
CREATE INDEX idx_user_email ON users(email);

// ✅ Good: Lazy load components
const Dashboard = lazy(() => import('./Dashboard'));
```

---

## 12. Checklist Before Submitting PR

- [ ] Code follows naming conventions
- [ ] Code is properly formatted (Prettier)
- [ ] No linting errors (ESLint)
- [ ] Tests added/updated and all passing (80%+ coverage)
- [ ] Comments added for complex logic
- [ ] No hardcoded secrets or sensitive data
- [ ] No console.log statements left (except for logging library)
- [ ] Documentation updated if needed
- [ ] Commit messages follow convention
- [ ] No breaking changes or documented if necessary
