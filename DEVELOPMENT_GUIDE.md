# Luxury Events Catering - Development Guide

## Quick Start

### Prerequisites

- **Node.js:** 20.x LTS
- **npm:** 10.x or **yarn:** 4.x
- **Docker:** 24.x
- **PostgreSQL:** 15.x
- **Git:** 2.40+

### Local Development Setup

#### 1. Clone the Repository

```bash
git clone https://github.com/MgcinaTE/luxury-events-catering.git
cd luxury-events-catering
```

#### 2. Install Dependencies

```bash
# Install root dependencies (monorepo setup)
npm install

# or with yarn
yarn install
```

#### 3. Start Services with Docker

```bash
# Start PostgreSQL, Redis, and optional services
docker-compose -f docker/docker-compose.yml up -d

# Verify services are running
docker ps
```

#### 4. Setup Environment Variables

**Backend:**
```bash
cp backend/.env.example backend/.env
# Edit backend/.env with your configuration
```

```env
# Database
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/luxury_events

# Authentication
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_EXPIRATION=15m
REFRESH_TOKEN_SECRET=your-refresh-token-secret
REFRESH_TOKEN_EXPIRATION=7d

# Stripe
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Email Service
SENDGRID_API_KEY=SG.xxx
SENDGRID_FROM_EMAIL=noreply@luxuryevents.com

# AWS S3 (for PDFs and images)
AWS_ACCESS_KEY_ID=xxx
AWS_SECRET_ACCESS_KEY=xxx
AWS_S3_BUCKET=luxury-events-catering
AWS_REGION=us-east-1

# Application
NODE_ENV=development
LOG_LEVEL=info
CORS_ORIGIN=http://localhost:3000
```

**Frontend:**
```bash
cp frontend/.env.example frontend/.env
# Edit frontend/.env with your configuration
```

```env
VITE_API_BASE_URL=http://localhost:3001/api
VITE_JWT_STORAGE_KEY=auth_token
VITE_APP_NAME=Luxury Events Catering
```

#### 5. Initialize Database

```bash
# Run migrations
npm run -w backend migrate:up

# Seed sample data
npm run -w backend seed:db
```

#### 6. Start Development Servers

**Terminal 1 - Backend:**
```bash
npm run -w backend dev
# API runs on http://localhost:3001
```

**Terminal 2 - Frontend:**
```bash
npm run -w frontend dev
# Frontend runs on http://localhost:3000
```

**Terminal 3 - Monitoring (Optional):**
```bash
docker-compose -f docker/docker-compose.monitoring.yml up -d
# Grafana on http://localhost:3000
# Prometheus on http://localhost:9090
```

---

## Project Organization

### Frontend (React/Next.js)

#### Available Scripts

```bash
# Development
npm run -w frontend dev          # Start dev server with hot reload
npm run -w frontend build        # Build for production
npm run -w frontend preview      # Preview production build
npm run -w frontend lint         # Run ESLint
npm run -w frontend format       # Format with Prettier
npm run -w frontend type-check   # Run TypeScript check

# Testing
npm run -w frontend test         # Run unit tests
npm run -w frontend test:watch   # Watch mode
npm run -w frontend test:coverage # Coverage report
npm run -w frontend e2e          # Run E2E tests
```

#### File Structure

```
frontend/src/
├── components/      # Reusable components
├── pages/          # Page components
├── hooks/          # Custom hooks
├── services/       # API services
├── store/          # Redux store
├── types/          # TypeScript types
├── utils/          # Utility functions
└── styles/         # Global styles
```

#### Key Hooks

```typescript
// Fetch events
const { events, loading, error } = useEvents({ status: 'booked' });

// Authentication
const { user, login, logout, isAuthenticated } = useAuth();

// API calls
const { data, loading, error, refetch } = useFetch('/api/events');
```

### Backend (Node.js/Express)

#### Available Scripts

```bash
# Development
npm run -w backend dev           # Start dev server with hot reload
npm run -w backend build         # Build TypeScript
npm run -w backend start         # Start production server

# Database
npm run -w backend migrate:up    # Run migrations
npm run -w backend migrate:down  # Rollback migrations
npm run -w backend seed:db       # Seed sample data

# Quality
npm run -w backend lint          # Run ESLint
npm run -w backend format        # Format with Prettier
npm run -w backend type-check    # Run TypeScript check

# Testing
npm run -w backend test          # Run unit tests
npm run -w backend test:watch    # Watch mode
npm run -w backend test:coverage # Coverage report
npm run -w backend test:e2e      # E2E tests
```

#### File Structure

```
backend/src/
├── controllers/     # Route handlers
├── services/        # Business logic
├── models/          # Database models
├── repositories/    # Data access layer
├── routes/          # Express routes
├── middleware/      # Middleware
├── validators/      # Input validation
├── types/           # TypeScript types
├── utils/           # Utility functions
└── config/          # Configuration
```

#### Key Services

```typescript
// Authentication
await AuthService.register(email, password, name);
const token = await AuthService.login(email, password);

// Events
const events = await EventService.list(filters);
const event = await EventService.getById(id);
await EventService.create(eventData);

// Quotations
const quotation = await QuotationService.create(eventId, services);
await QuotationService.approve(quotationId);
const pdf = await QuotationService.generatePdf(quotationId);

// Payments
const paymentIntent = await PaymentService.createPaymentIntent(bookingId);
await PaymentService.processPayment(bookingId, stripeToken);
```

---

## Common Development Tasks

### Adding a New Feature

#### 1. Create a Database Model

```sql
-- migrations/XXX_create_feature.sql
CREATE TABLE feature (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 2. Create Backend Service

```typescript
// backend/src/services/FeatureService.ts
export class FeatureService {
  static async create(data: FeaturePayload): Promise<Feature> {
    const feature = await featureRepository.save(data);
    return feature;
  }

  static async list(): Promise<Feature[]> {
    return featureRepository.find();
  }
}
```

#### 3. Create API Routes

```typescript
// backend/src/routes/features.routes.ts
router.post('/features', validate(createFeatureSchema), (req, res) => {
  const feature = await FeatureService.create(req.body);
  res.json({ status: 'success', data: feature });
});
```

#### 4. Create Frontend Component

```typescript
// frontend/src/components/FeatureForm.tsx
export const FeatureForm: React.FC = () => {
  const { features } = useFeatures();
  return <div>{/* component JSX */}</div>;
};
```

#### 5. Add Tests

```typescript
// backend/tests/unit/FeatureService.test.ts
describe('FeatureService', () => {
  it('should create feature', async () => {
    const feature = await FeatureService.create(mockData);
    expect(feature.id).toBeDefined();
  });
});
```

### Running Tests

#### Unit Tests
```bash
npm run -w backend test          # All tests
npm run -w backend test          # Specific test file
  -- FeatureService.test.ts
npm run -w backend test:watch    # Watch mode
npm run -w backend test:coverage # Coverage report
```

#### Integration Tests
```bash
npm run -w backend test:integration
```

#### E2E Tests
```bash
npm run -w frontend e2e          # Run Playwright tests
npm run -w frontend e2e --ui     # Open UI for debugging
```

### Database Migrations

#### Create a Migration

```bash
npm run -w backend migrate:create "add_feature_table"
```

This creates a new migration file:
```
backend/migrations/XXX_add_feature_table.sql
```

#### Run Migrations

```bash
npm run -w backend migrate:up    # Run all pending
npm run -w backend migrate:down  # Rollback last
npm run -w backend migrate:status # Show status
```

### Debugging

#### Backend Debugging

```bash
# VS Code launch.json
"version": "0.2.0",
"configurations": [
  {
    "type": "node",
    "request": "launch",
    "name": "Launch Backend",
    "runtimeExecutable": "npm",
    "runtimeArgs": ["run", "-w", "backend", "dev"],
    "console": "integratedTerminal"
  }
]
```

Run with F5 in VS Code, then set breakpoints.

#### Frontend Debugging

Use Chrome DevTools:
1. Open http://localhost:3000
2. Press F12 to open DevTools
3. Use React DevTools extension
4. Set breakpoints in Sources tab

#### API Testing

```bash
# Using cURL
curl -X GET http://localhost:3001/api/events \
  -H "Authorization: Bearer {token}"

# Using REST Client (VS Code extension)
# Create rest-api.http file
GET http://localhost:3001/api/events
Authorization: Bearer {token}
```

---

## Code Quality & Standards

### Linting

```bash
npm run -w frontend lint        # ESLint
npm run -w backend lint         # ESLint
npm run lint:fix               # Auto-fix issues
```

### Code Formatting

```bash
npm run format                  # Format all files with Prettier
npm run format:check            # Check formatting
```

### Type Checking

```bash
npm run type-check              # TypeScript check
npm run -w frontend type-check  # Frontend only
npm run -w backend type-check   # Backend only
```

### Pre-commit Hooks

Husky runs checks before commits:
```bash
# Automatically runs on git commit
# Runs linting, formatting, type-checking
```

---

## Common Issues & Solutions

### PostgreSQL Connection Failed

```bash
# Check if PostgreSQL is running
docker ps | grep postgres

# View logs
docker logs postgres

# Restart
docker-compose -f docker/docker-compose.yml restart postgres
```

### Port Already in Use

```bash
# Find process using port
lsof -i :3000      # Frontend
lsof -i :3001      # Backend
lsof -i :5432      # PostgreSQL

# Kill process
kill -9 <PID>
```

### Node Modules Issues

```bash
# Clear cache and reinstall
npm run clean
npm install
```

### Database Migration Failed

```bash
# Check migration status
npm run -w backend migrate:status

# Manual rollback
npm run -w backend migrate:down

# Fix migration file and retry
npm run -w backend migrate:up
```

---

## Deployment Checklists

### Pre-Deployment (Staging)

- [ ] Run all tests: `npm run test`
- [ ] Check code quality: `npm run lint`
- [ ] Type check: `npm run type-check`
- [ ] Build frontend: `npm run -w frontend build`
- [ ] Build backend: `npm run -w backend build`
- [ ] Review database migrations
- [ ] Load test endpoints
- [ ] Verify environment variables
- [ ] Run E2E tests: `npm run test:e2e`

### Deployment (Production)

- [ ] Merge to main branch
- [ ] Tag release: `git tag -a v1.0.0 -m "Release 1.0.0"`
- [ ] CI/CD pipeline runs automatically
- [ ] Monitor application logs
- [ ] Verify all endpoints responding
- [ ] Check database health
- [ ] Monitor error rates

### Post-Deployment

- [ ] Test critical user flows
- [ ] Monitor performance metrics
- [ ] Review error logs
- [ ] Check database backup completed
- [ ] Prepare rollback plan

---

## Resources

### Documentation
- [Architecture Guide](./ARCHITECTURE.md)
- [System Design](./SYSTEM_DESIGN.md)
- [API Specification](./API_SPEC.md)
- [Database Schema](./DATABASE_SCHEMA.md)
- [Code Standards](./CODE_STANDARDS.md)

### Tools & Libraries
- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Express.js Guide](https://expressjs.com)
- [PostgreSQL Docs](https://www.postgresql.org/docs/)
- [TypeORM Documentation](https://typeorm.io)

### External APIs
- [Stripe API](https://stripe.com/docs/api)
- [SendGrid Email API](https://docs.sendgrid.com)
- [AWS S3](https://docs.aws.amazon.com/s3/)

---

## Getting Help

1. **Check existing documentation** - Review docs/ folder
2. **Search issues** - Look for similar problems on GitHub Issues
3. **Review code examples** - Check tests/ for usage examples
4. **Ask team** - Slack/Discord for quick questions

---

## Next Steps

1. **Setup local environment** using Quick Start above
2. **Explore codebase** - Run `npm run dev` and poke around
3. **Read documentation** - Start with ARCHITECTURE.md
4. **Pick a task** - Check GitHub Issues labeled "good first issue"
5. **Create a PR** - Follow contribution guidelines
