# Luxury Events Catering - API Specification

## Overview

RESTful API for Luxury Events Catering application. All endpoints require authentication via JWT token unless otherwise noted.

**Base URL:** `https://api.luxuryevents.com/v1`
**Authentication:** Bearer token in Authorization header
**Response Format:** JSON
**Error Format:** Standardized error responses (see Error Handling)

---

## Authentication Endpoints

### Register User

**POST** `/auth/register`

**Description:** Create a new user account

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "firstName": "John",
  "lastName": "Doe",
  "phone": "+1234567890",
  "userType": "client" // or "admin"
}
```

**Response (201 Created):**
```json
{
  "status": "success",
  "data": {
    "id": "uuid-123",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "role": "client",
    "createdAt": "2026-08-28T10:00:00Z"
  }
}
```

**Errors:**
- 400: Invalid input
- 409: Email already exists

---

### Login

**POST** `/auth/login`

**Description:** Authenticate user and return JWT token

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!"
}
```

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 900,
    "user": {
      "id": "uuid-123",
      "email": "user@example.com",
      "role": "client"
    }
  }
}
```

**Errors:**
- 401: Invalid credentials
- 404: User not found

---

### Refresh Token

**POST** `/auth/refresh`

**Description:** Get new access token using refresh token

**Request Headers:**
```
Authorization: Bearer {refreshToken}
```

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 900
  }
}
```

---

### Logout

**POST** `/auth/logout`

**Description:** Invalidate current session

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {}
}
```

---

## Event Endpoints

### List Events

**GET** `/events`

**Description:** Get user's events with pagination

**Query Parameters:**
- `page` (integer): Page number (default: 1)
- `limit` (integer): Items per page (default: 20)
- `status` (string): Filter by status (draft, quoted, booked, completed)
- `sort` (string): Sort field (date, -date, status)

**Response (200 OK):**
```json
{
  "status": "success",
  "data": [
    {
      "id": "event-123",
      "title": "Wedding Reception",
      "description": "Elegant outdoor reception",
      "eventDate": "2026-12-15",
      "eventTime": "18:00",
      "location": "Central Park",
      "guestCount": 150,
      "dietaryRequirements": {
        "vegan": 10,
        "glutenFree": 5,
        "kosher": 3
      },
      "status": "booked",
      "createdAt": "2026-08-28T10:00:00Z",
      "updatedAt": "2026-08-28T10:00:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 45,
    "pages": 3
  }
}
```

---

### Create Event

**POST** `/events`

**Description:** Create a new event

**Request Body:**
```json
{
  "title": "Wedding Reception",
  "description": "Elegant outdoor reception",
  "eventDate": "2026-12-15",
  "eventTime": "18:00",
  "location": "Central Park",
  "guestCount": 150,
  "dietaryRequirements": {
    "vegan": 10,
    "glutenFree": 5,
    "kosher": 3
  }
}
```

**Response (201 Created):**
```json
{
  "status": "success",
  "data": {
    "id": "event-123",
    "title": "Wedding Reception",
    "status": "draft",
    "createdAt": "2026-08-28T10:00:00Z"
  }
}
```

**Errors:**
- 400: Invalid input
- 401: Unauthorized

---

### Get Event Details

**GET** `/events/{id}`

**Description:** Get details of a specific event

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "id": "event-123",
    "title": "Wedding Reception",
    "description": "Elegant outdoor reception",
    "eventDate": "2026-12-15",
    "eventTime": "18:00",
    "location": "Central Park",
    "guestCount": 150,
    "status": "booked",
    "quotations": [
      {
        "id": "quote-456",
        "totalPrice": 5000,
        "status": "approved"
      }
    ],
    "booking": {
      "id": "booking-789",
      "status": "confirmed"
    }
  }
}
```

---

### Update Event

**PUT** `/events/{id}`

**Description:** Update event details (only for draft events)

**Request Body:**
```json
{
  "title": "Wedding Reception - Updated",
  "guestCount": 175
}
```

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "id": "event-123",
    "title": "Wedding Reception - Updated",
    "guestCount": 175
  }
}
```

**Errors:**
- 400: Cannot update non-draft events
- 404: Event not found

---

### Delete Event

**DELETE** `/events/{id}`

**Description:** Cancel an event (only draft or quoted)

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {}
}
```

---

## Quotation Endpoints

### Request Quotation

**POST** `/quotations`

**Description:** Request a quotation for an event

**Request Body:**
```json
{
  "eventId": "event-123",
  "selectedServices": [
    {
      "serviceId": "service-456",
      "quantity": 1
    }
  ],
  "specialRequests": "Please include champagne service"
}
```

**Response (201 Created):**
```json
{
  "status": "success",
  "data": {
    "id": "quote-789",
    "eventId": "event-123",
    "totalPrice": 5000,
    "breakdown": {
      "basePrice": 1500,
      "servicePrice": 3000,
      "tax": 500
    },
    "validUntil": "2026-09-28",
    "status": "sent",
    "pdfUrl": "https://cdn.example.com/quotations/quote-789.pdf"
  }
}
```

---

### Get Quotation

**GET** `/quotations/{id}`

**Description:** Get quotation details

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "id": "quote-789",
    "eventId": "event-123",
    "totalPrice": 5000,
    "breakdown": { /* ... */ },
    "validUntil": "2026-09-28",
    "status": "approved",
    "approvedAt": "2026-08-28T12:30:00Z",
    "pdfUrl": "https://cdn.example.com/quotations/quote-789.pdf"
  }
}
```

---

### Approve Quotation

**PUT** `/quotations/{id}/approve`

**Description:** Client approves quotation

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "id": "quote-789",
    "status": "approved",
    "approvedAt": "2026-08-28T12:30:00Z"
  }
}
```

---

### Download Quotation PDF

**GET** `/quotations/{id}/pdf`

**Description:** Download quotation as PDF

**Response:** PDF file download

---

## Booking Endpoints

### Create Booking

**POST** `/bookings`

**Description:** Create a booking from an approved quotation

**Request Body:**
```json
{
  "quotationId": "quote-789",
  "paymentMethod": "card" // or "bank_transfer"
}
```

**Response (201 Created):**
```json
{
  "status": "success",
  "data": {
    "id": "booking-123",
    "quotationId": "quote-789",
    "eventId": "event-123",
    "bookingConfirmation": "BOOK-2026-08-001",
    "totalAmount": 5000,
    "paymentStatus": "pending",
    "status": "confirmed",
    "createdAt": "2026-08-28T12:30:00Z"
  }
}
```

---

### Get Booking

**GET** `/bookings/{id}`

**Description:** Get booking details

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "id": "booking-123",
    "quotationId": "quote-789",
    "eventId": "event-123",
    "bookingConfirmation": "BOOK-2026-08-001",
    "totalAmount": 5000,
    "paymentStatus": "completed",
    "status": "confirmed",
    "assignedStaff": [
      { "id": "staff-456", "name": "John Chef", "role": "Head Chef" }
    ],
    "invoice": {
      "id": "invoice-789",
      "number": "INV-2026-08-001",
      "amount": 5000
    }
  }
}
```

---

### List Bookings

**GET** `/bookings`

**Query Parameters:**
- `page` (integer): Page number
- `limit` (integer): Items per page
- `status` (string): Filter by status

**Response (200 OK):**
```json
{
  "status": "success",
  "data": [ /* array of bookings */ ],
  "meta": { "page": 1, "limit": 20, "total": 5 }
}
```

---

### Cancel Booking

**PUT** `/bookings/{id}/cancel`

**Description:** Cancel a booking (only before event date)

**Request Body:**
```json
{
  "reason": "Client requested cancellation"
}
```

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "id": "booking-123",
    "status": "cancelled",
    "refundAmount": 5000,
    "refundStatus": "processed"
  }
}
```

---

## Payment Endpoints

### Create Payment Intent

**POST** `/payments/intent`

**Description:** Initialize payment for a booking (Stripe)

**Request Body:**
```json
{
  "bookingId": "booking-123",
  "amount": 5000,
  "currency": "USD"
}
```

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "clientSecret": "pi_1234_secret_5678",
    "publishableKey": "pk_live_abc123"
  }
}
```

---

### Confirm Payment

**POST** `/payments/confirm`

**Description:** Confirm payment after client completes Stripe flow

**Request Body:**
```json
{
  "bookingId": "booking-123",
  "paymentIntentId": "pi_1234567890"
}
```

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "bookingId": "booking-123",
    "paymentStatus": "completed",
    "transactionId": "ch_1234567890",
    "amount": 5000
  }
}
```

---

### Stripe Webhook

**POST** `/payments/webhook`

**Description:** Webhook endpoint for Stripe events

**Response (200 OK):**
```json
{
  "status": "success",
  "received": true
}
```

---

## Admin Endpoints

### List All Events

**GET** `/admin/events`

**Description:** List all events (admin only)

**Query Parameters:**
- `page`, `limit`, `status`, `sort`
- `userEmail` (string): Filter by user email
- `dateFrom`, `dateTo`: Date range filter

**Response:** Paginated list of all events

---

### Get Dashboard Analytics

**GET** `/admin/analytics`

**Description:** Get dashboard metrics and analytics

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "totalEvents": 1234,
    "totalBookings": 856,
    "totalRevenue": 450000,
    "pendingQuotations": 23,
    "upcomingEvents": 45,
    "revenueByMonth": { /* ... */ },
    "topServices": [ /* ... */ ]
  }
}
```

---

### Manage Staff

**GET** `/admin/staff`

**Description:** List all staff members

**Response (200 OK):**
```json
{
  "status": "success",
  "data": [
    {
      "id": "staff-456",
      "name": "John Chef",
      "role": "Head Chef",
      "email": "john@example.com",
      "assignedEvents": 12,
      "availability": "Available"
    }
  ]
}
```

---

### Assign Staff to Event

**POST** `/admin/events/{eventId}/assign-staff`

**Description:** Assign staff to an event

**Request Body:**
```json
{
  "staffId": "staff-456",
  "role": "Head Chef"
}
```

**Response (200 OK):**
```json
{
  "status": "success",
  "data": { /* updated event */ }
}
```

---

## Error Handling

### Error Response Format

```json
{
  "status": "error",
  "error": {
    "code": "INVALID_INPUT",
    "message": "Validation failed",
    "details": [
      {
        "field": "guestCount",
        "message": "Must be between 1 and 1000"
      }
    ]
  }
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| INVALID_INPUT | 400 | Validation failed |
| UNAUTHORIZED | 401 | Missing/invalid authentication |
| FORBIDDEN | 403 | Insufficient permissions |
| NOT_FOUND | 404 | Resource not found |
| CONFLICT | 409 | Resource conflict (e.g., duplicate) |
| INTERNAL_ERROR | 500 | Server error |
| SERVICE_UNAVAILABLE | 503 | Service temporarily unavailable |

---

## Rate Limiting

- **Default:** 100 requests per minute per IP, 1000 per minute per user
- **Headers:**
  - `X-RateLimit-Limit`: Request limit
  - `X-RateLimit-Remaining`: Requests remaining
  - `X-RateLimit-Reset`: Unix timestamp when limit resets

---

## Pagination

All list endpoints support pagination:
- `page` (integer): Page number (1-indexed)
- `limit` (integer): Items per page (max 100)

Response includes metadata:
```json
{
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 234,
    "pages": 12
  }
}
```

---

## Sorting

Use `sort` query parameter:
- Ascending: `sort=fieldName`
- Descending: `sort=-fieldName`

Example: `GET /events?sort=-eventDate` (newest first)

---

## Filtering

Common filters available on list endpoints:
- `status`: Filter by status
- `userEmail`: Filter by user
- `dateFrom`, `dateTo`: Date range
- `createdFrom`, `createdTo`: Creation date range

---

## Timestamps

All timestamps are in ISO 8601 format: `2026-08-28T14:08:33Z`

---

## Testing

### Sample cURL Requests

```bash
# Register
curl -X POST https://api.luxuryevents.com/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"Pass123!"}'

# Login
curl -X POST https://api.luxuryevents.com/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"Pass123!"}'

# Create Event (with token)
curl -X POST https://api.luxuryevents.com/v1/events \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer {accessToken}" \
  -d '{"title":"Wedding","guestCount":150}'
```
