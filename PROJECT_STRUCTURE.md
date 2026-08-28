# Luxury Events Catering - Project Structure

## Root Directory Layout

```
luxury-events-catering/
├── .github/                      # GitHub configuration
│   ├── workflows/
│   │   ├── ci.yml               # CI pipeline
│   │   ├── deploy.yml           # Deployment pipeline
│   │   └── codeql.yml           # Security scanning
│   └── ISSUE_TEMPLATE/
├── frontend/                     # Next.js/React web application
│   ├── public/
│   │   ├── images/
│   │   ├── icons/
│   │   └── favicon.ico
│   ├── src/
│   │   ├── components/
│   │   │   ├── common/          # Shared components
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── Footer.tsx
│   │   │   │   ├── Navbar.tsx
│   │   │   │   └── Button.tsx
│   │   │   ├── events/
│   │   │   │   ├── EventList.tsx
│   │   │   │   ├── EventCard.tsx
│   │   │   │   ├── EventForm.tsx
│   │   │   │   └── EventDetail.tsx
│   │   │   ├── quotations/
│   │   │   │   ├── QuotationForm.tsx
│   │   │   │   ├── QuotationView.tsx
│   │   │   │   └── PriceCalculator.tsx
│   │   │   ├── bookings/
│   │   │   │   ├── BookingForm.tsx
│   │   │   │   └── BookingList.tsx
│   │   │   └── admin/
│   │   │       ├── Dashboard.tsx
│   │   │       ├── UserManagement.tsx
│   │   │       └── AnalyticsPanel.tsx
│   │   ├── pages/                # Next.js pages
│   │   │   ├── index.tsx         # Home page
│   │   │   ├── events/
│   │   │   │   ├── index.tsx
│   │   │   │   ├── [id].tsx
│   │   │   │   └── create.tsx
│   │   │   ├── quotations/
│   │   │   ├── bookings/
│   │   │   ├── admin/
│   │   │   ├── login.tsx
│   │   │   ├── register.tsx
│   │   │   ├── profile.tsx
│   │   │   └── 404.tsx
│   │   ├── hooks/                # Custom React hooks
│   │   │   ├── useAuth.ts
│   │   │   ├── useEvents.ts
│   │   │   ├── useQuotations.ts
│   │   │   ├── useBookings.ts
│   │   │   └── useFetch.ts
│   │   ├── services/             # API communication
│   │   │   ├── api.ts            # Axios instance
│   │   │   ├── eventService.ts
│   │   │   ├── authService.ts
│   │   │   ├── quotationService.ts
│   │   │   ├── bookingService.ts
│   │   │   └── paymentService.ts
│   │   ├── store/                # Redux state management
│   │   │   ├── slices/
│   │   │   │   ├── authSlice.ts
│   │   │   │   ├── eventSlice.ts
│   │   │   │   └── uiSlice.ts
│   │   │   ├── middleware/
│   │   │   └── index.ts
│   │   ├── types/                # TypeScript interfaces
│   │   │   ├── index.ts
│   │   │   ├── api.ts
│   │   │   ├── domain.ts
│   │   │   └── forms.ts
│   │   ├── utils/                # Utility functions
│   │   │   ├── dateHelpers.ts
│   │   │   ├── priceCalculator.ts
│   │   │   ├── validators.ts
│   │   │   ├── formatters.ts
│   │   │   └── constants.ts
│   │   ├── styles/               # Global styles
│   │   │   ├── globals.css
│   │   │   ├── variables.css
│   │   │   └── tailwind.css
│   │   ├── config/
│   │   │   ├── env.ts
│   │   │   └── api.ts
│   │   ├── middleware/           # Next.js middleware
│   │   │   └── auth.ts
│   │   └── app.tsx               # Root component
│   ├── public/
│   ├── tests/                    # Test files
│   │   ├── __mocks__/
│   │   ├── unit/
│   │   ├── integration/
│   │   └── e2e/
│   ├── .env.example
│   ├── .eslintrc.js
│   ├── .prettierrc
│   ├── tsconfig.json
│   ├── next.config.js
│   ├── package.json
│   └── README.md
│
├── backend/                      # Node.js/Express API
│   ├── src/
│   │   ├── controllers/          # Route handlers
│   │   │   ├── authController.ts
│   │   │   ├── eventController.ts
│   │   │   ├── quotationController.ts
│   │   │   ├── bookingController.ts
│   │   │   ├── paymentController.ts
│   │   │   └── adminController.ts
│   │   ├── services/             # Business logic
│   │   │   ├── AuthService.ts
│   │   │   ├── EventService.ts
│   │   │   ├── QuotationService.ts
│   │   │   ├── BookingService.ts
│   │   │   ├── PaymentService.ts
│   │   │   ├── EmailService.ts
│   │   │   └── PdfService.ts
│   │   ├── models/               # Database models (TypeORM)
│   │   │   ├── User.ts
│   │   │   ├── Event.ts
│   │   │   ├── Quotation.ts
│   │   │   ├── Booking.ts
│   │   │   ├── Payment.ts
│   │   │   ├── Invoice.ts
│   │   │   └── Service.ts
│   │   ├── repositories/         # Data access layer
│   │   │   ├── UserRepository.ts
│   │   │   ├── EventRepository.ts
│   │   │   ├── QuotationRepository.ts
│   │   │   └── BookingRepository.ts
│   │   ├── routes/               # Express routes
│   │   │   ├── auth.routes.ts
│   │   │   ├── events.routes.ts
│   │   │   ├── quotations.routes.ts
│   │   │   ├── bookings.routes.ts
│   │   │   ├── payments.routes.ts
│   │   │   ├── admin.routes.ts
│   │   │   └── index.ts
│   │   ├── middleware/           # Express middleware
│   │   │   ├── auth.middleware.ts
│   │   │   ├── validation.middleware.ts
│   │   │   ├── errorHandler.middleware.ts
│   │   │   ├── logging.middleware.ts
│   │   │   └── cors.middleware.ts
│   │   ├── validators/           # Input validation schemas
│   │   │   ├── eventValidator.ts
│   │   │   ├── quotationValidator.ts
│   │   │   ├── bookingValidator.ts
│   │   │   └── authValidator.ts
│   │   ├── types/                # TypeScript interfaces
│   │   │   ├── index.ts
│   │   │   ├── api.ts
│   │   │   └── domain.ts
│   │   ├── utils/                # Utility functions
│   │   │   ├── logger.ts
│   │   │   ├── jwt.utils.ts
│   │   │   ├── email.utils.ts
│   │   │   ├── hash.utils.ts
│   │   │   └── errors.ts
│   │   ├── config/
│   │   │   ├── database.ts
│   │   │   ├── redis.ts
│   │   │   ├── env.ts
│   │   │   └── stripe.ts
│   │   ├── jobs/                 # Async jobs
│   │   │   ├── sendEmailJob.ts
│   │   │   ├── generateInvoiceJob.ts
│   │   │   └── scheduler.ts
│   │   └── app.ts                # Express app setup
│   ├── migrations/               # Database migrations
│   │   ├── 1_create_users.sql
│   │   ├── 2_create_events.sql
│   │   └── 3_create_quotations.sql
│   ├── tests/
│   │   ├── __mocks__/
│   │   ├── unit/
│   │   ├── integration/
│   │   └── e2e/
│   ├── .env.example
│   ├── .eslintrc.js
│   ├── .prettierrc
│   ├── jest.config.js
│   ├── tsconfig.json
│   ├── package.json
│   └── README.md
│
├── shared/                       # Shared code between frontend/backend
│   ├── types/
│   │   ├── api.ts                # API request/response types
│   │   ├── domain.ts             # Business domain types
│   │   └── index.ts
│   ├── constants/
│   │   ├── events.ts
│   │   ├── pricing.ts
│   │   └── index.ts
│   ├── utils/
│   │   ├── validators.ts
│   │   ├── formatters.ts
│   │   └── index.ts
│   └── package.json
│
├── docker/                       # Docker configuration
│   ├── Dockerfile.backend
│   ├── Dockerfile.frontend
│   └── docker-compose.yml
│
├── scripts/                      # Utility scripts
│   ├── seed-db.ts                # Database seeding
│   ├── migrate-db.ts             # Run migrations
│   └── generate-types.ts         # Type generation
│
├── docs/                         # Documentation
│   ├── ARCHITECTURE.md           # System architecture
│   ├── SYSTEM_DESIGN.md          # Detailed design
│   ├── CODE_STANDARDS.md         # Code guidelines
│   ├── API.md                    # API documentation
│   ├── DATABASE.md               # Database schema
│   ├── DEPLOYMENT.md             # Deployment guide
│   ├── CONTRIBUTING.md           # Contribution guidelines
│   └── README.md
│
├── .gitignore
├── .github-app.yml               # Copilot configuration
├── .env.example
├── docker-compose.yml
├── package.json                  # Root workspace config
├── turbo.json                    # Monorepo build config
├── ARCHITECTURE.md
├── SYSTEM_DESIGN.md
├── CODE_STANDARDS.md
├── API_SPEC.md
├── DATABASE_SCHEMA.md
├── DEVELOPMENT_GUIDE.md
├── LICENSE
└── README.md
```

## Monorepo Structure (if using Turbo/Nx)

The project uses a monorepo structure with three main workspaces:
- **frontend:** React/Next.js web application
- **backend:** Node.js/Express API
- **shared:** Shared types and utilities

This allows code sharing while maintaining clear separation of concerns.

## Directory Purpose Reference

| Directory | Purpose |
|-----------|---------|
| `components/` | Reusable React components |
| `pages/` | Next.js page components (auto-routed) |
| `services/` | API communication & business logic |
| `hooks/` | Custom React hooks |
| `store/` | Redux state management |
| `types/` | TypeScript interfaces & types |
| `utils/` | Utility & helper functions |
| `styles/` | Global & component CSS |
| `middleware/` | Express/Next.js middleware |
| `models/` | TypeORM entity models |
| `repositories/` | Database access layer |
| `validators/` | Input validation schemas |
| `tests/` | Test files (mirror src structure) |
| `migrations/` | Database schema migrations |
| `scripts/` | Build & utility scripts |
| `docs/` | Documentation files |

## Key Rules

1. **No circular dependencies** - Enforce one-way dependency flow
2. **Shared utilities** - Common functions go in `utils/` or `shared/`
3. **Type definitions** - Always defined in `types/` directory
4. **Tests colocated** - Keep tests near source files or in `tests/` directory
5. **Configuration isolated** - All config in `config/` directory
6. **Services layer** - Business logic separated from controllers/components
7. **Models/Entities** - Database models in `models/` directory

## Naming Patterns

- **Components:** PascalCase (`EventCard.tsx`)
- **Utilities:** camelCase (`dateHelpers.ts`)
- **Services:** PascalCase (`EventService.ts`)
- **Hooks:** camelCase with `use` prefix (`useEvents.ts`)
- **Types:** PascalCase interfaces/types (`EventPayload`)
- **Folders:** kebab-case or camelCase (`event-services` or `eventServices`)
