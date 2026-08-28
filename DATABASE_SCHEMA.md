# Luxury Events Catering - Database Schema

## Database Overview

**Database:** PostgreSQL 15+
**ORM:** TypeORM or Prisma
**Connection Pool:** pgBouncer (production)

---

## Core Tables

### Users Table

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  phone VARCHAR(20),
  role ENUM ('client', 'admin', 'staff', 'superadmin') NOT NULL DEFAULT 'client',
  avatar_url VARCHAR(500),
  bio TEXT,
  is_active BOOLEAN DEFAULT true,
  email_verified BOOLEAN DEFAULT false,
  email_verified_at TIMESTAMP,
  two_factor_enabled BOOLEAN DEFAULT false,
  last_login_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  deleted_at TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_created_at ON users(created_at);
```

---

### Events Table

```sql
CREATE TABLE events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  event_date DATE NOT NULL,
  event_time TIME NOT NULL,
  location VARCHAR(500) NOT NULL,
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  guest_count INT NOT NULL CHECK (guest_count > 0 AND guest_count <= 10000),
  dietary_requirements JSONB DEFAULT '{}',
  event_type ENUM ('wedding', 'corporate', 'birthday', 'other') NOT NULL,
  special_requirements TEXT,
  status ENUM ('draft', 'quoted', 'booked', 'completed', 'cancelled') DEFAULT 'draft',
  budget_min DECIMAL(10, 2),
  budget_max DECIMAL(10, 2),
  notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  deleted_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX idx_events_user_id ON events(user_id);
CREATE INDEX idx_events_status ON events(status);
CREATE INDEX idx_events_event_date ON events(event_date);
CREATE INDEX idx_events_created_at ON events(created_at DESC);
```

---

### Services Table

```sql
CREATE TABLE services (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  category VARCHAR(100) NOT NULL,
  base_price DECIMAL(10, 2) NOT NULL,
  price_per_person DECIMAL(10, 2),
  min_guests INT DEFAULT 0,
  max_guests INT,
  preparation_time_hours INT DEFAULT 2,
  service_time_hours INT,
  image_url VARCHAR(500),
  is_active BOOLEAN DEFAULT true,
  is_featured BOOLEAN DEFAULT false,
  rating DECIMAL(3, 2) DEFAULT 0,
  total_reviews INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE INDEX idx_services_category ON services(category);
CREATE INDEX idx_services_is_active ON services(is_active);
CREATE INDEX idx_services_rating ON services(rating DESC);
```

---

### Quotations Table

```sql
CREATE TABLE quotations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_id UUID NOT NULL,
  quotation_number VARCHAR(50) UNIQUE NOT NULL,
  subtotal DECIMAL(10, 2) NOT NULL,
  tax_amount DECIMAL(10, 2) NOT NULL,
  discount_amount DECIMAL(10, 2) DEFAULT 0,
  total_price DECIMAL(10, 2) NOT NULL,
  breakdown JSONB NOT NULL,
  validity_start_date DATE NOT NULL,
  validity_end_date DATE NOT NULL,
  status ENUM ('draft', 'sent', 'approved', 'rejected', 'expired') DEFAULT 'draft',
  sent_at TIMESTAMP,
  approved_at TIMESTAMP,
  approved_by UUID,
  notes TEXT,
  pdf_url VARCHAR(500),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (event_id) REFERENCES events(id) ON DELETE CASCADE,
  FOREIGN KEY (approved_by) REFERENCES users(id) ON DELETE SET NULL
);

CREATE INDEX idx_quotations_event_id ON quotations(event_id);
CREATE INDEX idx_quotations_status ON quotations(status);
CREATE INDEX idx_quotations_validity_end_date ON quotations(validity_end_date);
CREATE UNIQUE INDEX idx_quotations_number ON quotations(quotation_number);
```

---

### Bookings Table

```sql
CREATE TABLE bookings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  quotation_id UUID NOT NULL,
  event_id UUID NOT NULL,
  user_id UUID NOT NULL,
  booking_confirmation VARCHAR(50) UNIQUE NOT NULL,
  booking_date DATE NOT NULL,
  total_amount DECIMAL(10, 2) NOT NULL,
  deposit_amount DECIMAL(10, 2),
  deposit_paid BOOLEAN DEFAULT false,
  deposit_paid_at TIMESTAMP,
  final_amount DECIMAL(10, 2),
  payment_status ENUM ('pending', 'partial', 'completed', 'failed') DEFAULT 'pending',
  status ENUM ('confirmed', 'completed', 'cancelled', 'rescheduled') DEFAULT 'confirmed',
  cancellation_reason TEXT,
  cancelled_at TIMESTAMP,
  refund_amount DECIMAL(10, 2),
  refund_status ENUM ('pending', 'processed', 'failed') DEFAULT 'pending',
  notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (quotation_id) REFERENCES quotations(id) ON DELETE RESTRICT,
  FOREIGN KEY (event_id) REFERENCES events(id) ON DELETE CASCADE,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX idx_bookings_user_id ON bookings(user_id);
CREATE INDEX idx_bookings_event_id ON bookings(event_id);
CREATE INDEX idx_bookings_status ON bookings(status);
CREATE INDEX idx_bookings_payment_status ON bookings(payment_status);
CREATE INDEX idx_bookings_created_at ON bookings(created_at DESC);
```

---

### Payments Table

```sql
CREATE TABLE payments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id UUID NOT NULL,
  amount DECIMAL(10, 2) NOT NULL,
  currency VARCHAR(3) DEFAULT 'USD',
  payment_type ENUM ('deposit', 'final', 'full') NOT NULL,
  payment_method ENUM ('card', 'bank_transfer', 'check') NOT NULL,
  payment_provider VARCHAR(50),
  transaction_id VARCHAR(255) UNIQUE,
  stripe_payment_intent_id VARCHAR(255),
  stripe_charge_id VARCHAR(255),
  status ENUM ('pending', 'success', 'failed', 'cancelled') DEFAULT 'pending',
  failure_reason TEXT,
  receipt_url VARCHAR(500),
  processed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (booking_id) REFERENCES bookings(id) ON DELETE CASCADE
);

CREATE INDEX idx_payments_booking_id ON payments(booking_id);
CREATE INDEX idx_payments_status ON payments(status);
CREATE INDEX idx_payments_created_at ON payments(created_at DESC);
CREATE UNIQUE INDEX idx_payments_transaction_id ON payments(transaction_id);
```

---

### Invoices Table

```sql
CREATE TABLE invoices (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id UUID NOT NULL,
  invoice_number VARCHAR(50) UNIQUE NOT NULL,
  invoice_date DATE NOT NULL,
  due_date DATE NOT NULL,
  subtotal DECIMAL(10, 2) NOT NULL,
  tax_amount DECIMAL(10, 2) NOT NULL,
  total_amount DECIMAL(10, 2) NOT NULL,
  amount_paid DECIMAL(10, 2) DEFAULT 0,
  status ENUM ('draft', 'sent', 'overdue', 'paid', 'cancelled') DEFAULT 'draft',
  sent_at TIMESTAMP,
  paid_at TIMESTAMP,
  notes TEXT,
  pdf_url VARCHAR(500),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (booking_id) REFERENCES bookings(id) ON DELETE CASCADE
);

CREATE INDEX idx_invoices_booking_id ON invoices(booking_id);
CREATE INDEX idx_invoices_status ON invoices(status);
CREATE INDEX idx_invoices_invoice_date ON invoices(invoice_date);
CREATE UNIQUE INDEX idx_invoices_number ON invoices(invoice_number);
```

---

### Quotation Services (Bridge Table)

```sql
CREATE TABLE quotation_services (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  quotation_id UUID NOT NULL,
  service_id UUID NOT NULL,
  quantity INT NOT NULL DEFAULT 1,
  unit_price DECIMAL(10, 2) NOT NULL,
  line_total DECIMAL(10, 2) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (quotation_id) REFERENCES quotations(id) ON DELETE CASCADE,
  FOREIGN KEY (service_id) REFERENCES services(id) ON DELETE RESTRICT,
  UNIQUE KEY unique_quotation_service (quotation_id, service_id)
);

CREATE INDEX idx_quotation_services_quotation_id ON quotation_services(quotation_id);
CREATE INDEX idx_quotation_services_service_id ON quotation_services(service_id);
```

---

### Booking Staff Assignment (Bridge Table)

```sql
CREATE TABLE booking_staff_assignments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id UUID NOT NULL,
  user_id UUID NOT NULL,
  role VARCHAR(100) NOT NULL,
  assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  status ENUM ('assigned', 'confirmed', 'completed') DEFAULT 'assigned',
  notes TEXT,
  FOREIGN KEY (booking_id) REFERENCES bookings(id) ON DELETE CASCADE,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX idx_booking_staff_booking_id ON booking_staff_assignments(booking_id);
CREATE INDEX idx_booking_staff_user_id ON booking_staff_assignments(user_id);
```

---

### Audit Log Table

```sql
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID,
  action VARCHAR(100) NOT NULL,
  entity_type VARCHAR(100) NOT NULL,
  entity_id UUID NOT NULL,
  old_values JSONB,
  new_values JSONB,
  ip_address VARCHAR(45),
  user_agent TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL
);

CREATE INDEX idx_audit_logs_entity ON audit_logs(entity_type, entity_id);
CREATE INDEX idx_audit_logs_created_at ON audit_logs(created_at DESC);
CREATE INDEX idx_audit_logs_user_id ON audit_logs(user_id);
```

---

## Relationships Diagram

```
users (1) ──┬─→ (M) events
            ├─→ (M) quotations (as approved_by)
            ├─→ (M) bookings
            └─→ (M) booking_staff_assignments

events (1) ──→ (M) quotations
events (1) ──→ (M) bookings

quotations (1) ──→ (M) quotation_services
quotations (1) ──→ (1) bookings

bookings (1) ──→ (M) payments
bookings (1) ──→ (1) invoices
bookings (1) ──→ (M) booking_staff_assignments

services (1) ──→ (M) quotation_services

booking_staff_assignments:
  booking_id → bookings
  user_id → users
```

---

## Migrations

### Migration Versioning

Migrations follow semantic versioning:
```
migrations/
├── 001_create_users.sql
├── 002_create_events.sql
├── 003_create_services.sql
├── 004_create_quotations.sql
├── 005_create_bookings.sql
├── 006_create_payments.sql
├── 007_create_invoices.sql
├── 008_create_audit_logs.sql
└── 009_add_constraints.sql
```

### Running Migrations

```bash
# Up
npm run migrate:up

# Down
npm run migrate:down

# Status
npm run migrate:status
```

---

## Performance Considerations

### Indexing Strategy

1. **Foreign Keys:** Indexed automatically
2. **Status Fields:** Indexed for filtering
3. **Dates:** Indexed for range queries
4. **Timestamps:** Indexed for sorting
5. **High-cardinality fields:** Indexed if frequently queried

### Query Optimization

- Use `EXPLAIN ANALYZE` for slow queries
- Avoid full table scans
- Use pagination for large result sets
- Consider caching with Redis

### Partitioning (Future)

For scalability, consider partitioning on:
- `events` by `event_date` (monthly)
- `payments` by `created_at` (quarterly)
- `audit_logs` by `created_at` (monthly)

---

## Data Retention Policies

| Table | Retention | Notes |
|-------|-----------|-------|
| users | Indefinite | With soft delete |
| events | 7 years | For regulatory/audit |
| quotations | 7 years | Compliance requirement |
| bookings | 7 years | Permanent record |
| payments | 7 years | PCI-DSS requirement |
| invoices | 7 years | Tax compliance |
| audit_logs | 3 years | Compliance |

---

## Backup Strategy

- **Frequency:** Daily automated backups
- **Retention:** 30-day rolling backup window
- **Location:** S3 with geo-redundancy
- **Recovery Time Objective (RTO):** 1 hour
- **Recovery Point Objective (RPO):** 15 minutes

---

## Disaster Recovery

1. **Automated daily backups** to S3
2. **Point-in-time recovery** capability
3. **Read replicas** for failover
4. **Regular restore testing** (monthly)
