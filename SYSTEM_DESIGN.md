# Luxury Events Catering - System Design Document

## 1. High-Level System Design

### 1.1 System Goals
- **Scalability:** Support 100K+ concurrent users and 50K+ events/month
- **Reliability:** 99.9% uptime SLA
- **Performance:** <200ms API response times, <3s page load
- **Security:** OWASP Top 10 compliance, PCI-DSS certification
- **Usability:** Intuitive UI for both clients and administrators

### 1.2 User Types
1. **Clients:** Browse services, request quotes, make bookings
2. **Administrators:** Manage events, process bookings, generate reports
3. **Staff:** View assigned events, manage logistics
4. **Superadmins:** System-wide configuration and monitoring

---

## 2. Core Workflows

### 2.1 Quotation Request Flow
```
Client submits form
    ↓
Quotation Service validates input
    ↓
Calculate pricing (base + customizations)
    ↓
Generate PDF with quote details
    ↓
Store in database
    ↓
Send email to client + notify admin
    ↓
Client receives quote (30-day validity)
    ↓
Client approves → converts to booking
```

### 2.2 Event Booking Flow
```
Client selects approved quotation
    ↓
Payment Service initializes payment
    ↓
Client completes payment (Stripe/PayPal)
    ↓
Booking confirmed + event locked
    ↓
Email confirmation sent
    ↓
Admin notified to assign staff
    ↓
Event appears on calendar
    ↓
Automated reminders (1 week, 1 day before)
```

### 2.3 Admin Event Management Flow
```
Admin creates/edits event
    ↓
Assigns catering staff and menu
    ↓
Sends internal confirmation
    ↓
Event appears on team calendar
    ↓
System generates prep checklist
    ↓
Staff marks tasks complete
    ↓
Post-event: Invoice & feedback collection
```

---

## 3. Data Model & Schema

### 3.1 Core Entities

```sql
-- Users (Clients, Admins, Staff)
Table: users
  id (UUID) PRIMARY KEY
  email (VARCHAR) UNIQUE
  password_hash (VARCHAR)
  first_name (VARCHAR)
  last_name (VARCHAR)
  phone (VARCHAR)
  role (ENUM: 'client', 'admin', 'staff', 'superadmin')
  created_at (TIMESTAMP)
  updated_at (TIMESTAMP)

-- Events
Table: events
  id (UUID) PRIMARY KEY
  user_id (FK → users)
  title (VARCHAR)
  description (TEXT)
  event_date (DATE)
  event_time (TIME)
  location (VARCHAR)
  guest_count (INT)
  dietary_requirements (JSON)
  status (ENUM: 'draft', 'quoted', 'booked', 'completed', 'cancelled')
  created_at (TIMESTAMP)
  updated_at (TIMESTAMP)

-- Services & Pricing
Table: services
  id (UUID) PRIMARY KEY
  name (VARCHAR)
  description (TEXT)
  base_price (DECIMAL)
  price_per_person (DECIMAL)
  category (VARCHAR)
  is_active (BOOLEAN)
  created_at (TIMESTAMP)

-- Quotations
Table: quotations
  id (UUID) PRIMARY KEY
  event_id (FK → events)
  total_price (DECIMAL)
  breakdown (JSON)
  validity_period (DATE)
  status (ENUM: 'draft', 'sent', 'approved', 'rejected', 'expired')
  pdf_url (VARCHAR)
  created_at (TIMESTAMP)
  approved_at (TIMESTAMP)

-- Bookings
Table: bookings
  id (UUID) PRIMARY KEY
  quotation_id (FK → quotations)
  payment_status (ENUM: 'pending', 'completed', 'failed', 'refunded')
  booking_confirmation (VARCHAR)
  assigned_staff (JSON)
  created_at (TIMESTAMP)
  paid_at (TIMESTAMP)

-- Payments
Table: payments
  id (UUID) PRIMARY KEY
  booking_id (FK → bookings)
  amount (DECIMAL)
  currency (VARCHAR)
  payment_method (VARCHAR)
  stripe_transaction_id (VARCHAR)
  status (ENUM: 'pending', 'success', 'failed')
  created_at (TIMESTAMP)

-- Invoices
Table: invoices
  id (UUID) PRIMARY KEY
  booking_id (FK → bookings)
  invoice_number (VARCHAR) UNIQUE
  total_amount (DECIMAL)
  issued_date (DATE)
  due_date (DATE)
  status (ENUM: 'draft', 'sent', 'paid', 'overdue')
  pdf_url (VARCHAR)
```

### 3.2 Relationships
```
users (1) ──┬─→ (M) events
            ├─→ (M) quotations
            └─→ (M) bookings

events (1) ──→ (M) quotations
quotations (1) ──→ (1) bookings
bookings (1) ──→ (M) payments
bookings (1) ──→ (1) invoices
```

---

## 4. API Design

### 4.1 RESTful Endpoints

#### Authentication
```
POST   /api/auth/register           Register new user
POST   /api/auth/login              Login user
POST   /api/auth/refresh            Refresh JWT token
POST   /api/auth/logout             Logout user
POST   /api/auth/forgot-password    Initiate password reset
```

#### Events
```
GET    /api/events                  List user's events
POST   /api/events                  Create new event
GET    /api/events/:id              Get event details
PUT    /api/events/:id              Update event
DELETE /api/events/:id              Cancel event
```

#### Quotations
```
POST   /api/quotations              Request quotation
GET    /api/quotations/:id          Get quotation details
PUT    /api/quotations/:id/approve  Client approves quotation
GET    /api/quotations/:id/pdf      Download quotation as PDF
```

#### Bookings
```
POST   /api/bookings                Create booking from quotation
GET    /api/bookings                List user's bookings
GET    /api/bookings/:id            Get booking details
PUT    /api/bookings/:id/cancel     Cancel booking
```

#### Payments
```
POST   /api/payments/intent         Create Stripe payment intent
POST   /api/payments/webhook        Stripe webhook handler
GET    /api/payments/:id            Get payment status
```

#### Admin
```
GET    /api/admin/events            List all events (pagination)
GET    /api/admin/analytics         Get dashboard metrics
GET    /api/admin/staff             Manage staff assignments
GET    /api/admin/reports           Generate custom reports
```

### 4.2 Request/Response Format
```json
// Success Response
{
  "status": "success",
  "data": { /* entity data */ },
  "meta": {
    "timestamp": "2026-08-28T14:00:00Z",
    "request_id": "req-12345"
  }
}

// Error Response
{
  "status": "error",
  "error": {
    "code": "INVALID_INPUT",
    "message": "Event date must be in the future",
    "details": []
  }
}
```

---

## 5. Service Layer Architecture

### 5.1 Authentication Service
- Handle user registration and login
- Issue/validate JWT tokens
- Implement refresh token rotation
- Support OAuth 2.0 providers

### 5.2 Event Service
- CRUD operations for events
- Validate event data
- Calculate event metrics
- Manage event status transitions

### 5.3 Quotation Service
- Calculate dynamic pricing
- Generate PDF documents
- Manage quotation lifecycle
- Send notifications

### 5.4 Booking Service
- Create bookings from quotations
- Manage booking confirmations
- Handle cancellations and rescheduling
- Assign staff to events

### 5.5 Payment Service
- Integrate with Stripe/PayPal
- Process payments
- Generate invoices
- Handle refunds

---

## 6. Performance & Caching Strategy

### 6.1 Caching Layers
```
┌─────────────────────────────────────┐
│   Browser Cache (Static Assets)     │
│   TTL: 1 year for versioned files   │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│   CDN Cache (CSS, JS, Images)       │
│   TTL: 7 days                       │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│   Application Cache (Redis)         │
│   - Sessions: TTL 24h               │
│   - Service listings: TTL 1h        │
│   - User profiles: TTL 30m          │
│   - API responses: TTL 5-15m        │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│   Database (PostgreSQL)             │
│   With query result caching         │
└─────────────────────────────────────┘
```

### 6.2 Cache Invalidation
- Time-based expiration (TTL)
- Event-based invalidation (on updates)
- Manual cache clearing for critical data

---

## 7. Security Architecture

### 7.1 Authentication Flow
```
Client submits credentials
    ↓
Auth Service hashes and verifies
    ↓
Generate JWT (15-min expiry) + Refresh Token (7-day)
    ↓
Store refresh token in secure httpOnly cookie
    ↓
Return JWT in response
    ↓
Client includes JWT in Authorization header
    ↓
API validates JWT signature and expiry
    ↓
Request proceeds or returns 401/403
```

### 7.2 Data Protection
- Encryption at rest (AES-256)
- Encryption in transit (TLS 1.3)
- PCI-DSS compliance for payment data
- GDPR compliance for user data

### 7.3 API Security
- Rate limiting: 100 req/min per IP, 1000 req/min per user
- Input validation and sanitization
- CORS whitelist
- CSRF protection for form submissions

---

## 8. Deployment Architecture

### 8.1 Environment Configuration

**Development**
```
Frontend:  http://localhost:3000
Backend:   http://localhost:3001
Database:  PostgreSQL (local)
Cache:     Redis (local)
```

**Production**
```
Frontend:  CloudFront CDN → S3
Backend:   ALB → Auto-scaling ECS
Database:  RDS PostgreSQL (Multi-AZ)
Cache:     ElastiCache Redis
Storage:   S3 (PDFs, images)
```

### 8.2 CI/CD Pipeline
```
1. Developer pushes to feature branch
2. GitHub Actions runs tests + linting
3. Build Docker images
4. Push to registry
5. Deploy to staging environment
6. Run integration tests
7. Manual approval for production
8. Deploy to production (blue-green)
9. Health checks + monitoring
```

---

## 9. Monitoring & Observability

### 9.1 Metrics to Track
- API response times (p50, p95, p99)
- Database query performance
- Error rates and types
- User engagement metrics
- Payment success rate
- System resource utilization

### 9.2 Alerting Rules
- High error rate (>5%)
- Response time SLA breach (>500ms)
- Database connection pool exhaustion
- Redis memory usage >80%
- Disk space >90%

---

## 10. Timeline & Phases

**Phase 1 (Weeks 1-4):** Core authentication, user profiles, basic event CRUD
**Phase 2 (Weeks 5-8):** Quotation engine, pricing calculator, PDF generation
**Phase 3 (Weeks 9-12):** Payment integration, booking management, admin dashboard
**Phase 4 (Weeks 13-16):** Testing, performance optimization, security hardening
**Phase 5 (Week 17+):** Production deployment, monitoring, scaling
