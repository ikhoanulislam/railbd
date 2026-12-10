# RailBD - Software Architecture Document

## 1. Document Information

- Project: RailBD
- Document Version: 1.0
- Status: Initial Design
- Architecture: Modular Monolith
- Development Team: Solo Developer
- Related Document: PRD.md

## 2. Architecture Objectives

The architecture is designed to achieve:

- Separation of concerns
- Maintainability
- Scalability
- Security
- Reliability
- Testability
- Reusability
- Data integrity

## 3. High-Level System Architecture

RailBD follows a client-server architecture.

    Passenger / Staff / Admin
              |
              | HTTPS
              v
       Frontend Application
              |
              | REST API / JSON
              v
        Express.js Backend
              |
              v
       Authentication and RBAC
              |
              v
         Business Modules
              |
              v
         Data Access Layer
              |
              v
          MongoDB Database

External integrations:

- SSLCOMMERZ Payment Gateway
- Stripe Test Environment
- AI Model API
- Email Notification Service

External service credentials must remain on the backend.

## 4. Architecture Pattern

### Selected Pattern: Modular Monolith

The backend will be developed as a single deployable
application with clearly separated business modules.

Reasons for selecting this architecture:

- Suitable for a solo developer.
- Lower infrastructure complexity.
- Easier local development and debugging.
- Simplified deployment.
- Easier database transaction management.
- Clear separation of business responsibilities.
- Future migration to independent services is possible
  if justified by actual requirements.

Microservices are not required for the initial version.

## 5. Technology Stack

| Technology | Responsibility |
| --- | --- |
| HTML5 | Semantic webpage structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Application logic |
| ES6+ | Modern JavaScript features |
| DOM | Webpage interaction |
| BOM | Browser environment interaction |
| React | Component-based user interfaces |
| TypeScript | Static type safety |
| OOP | Selected object-oriented abstractions |
| Tailwind CSS | Utility-first styling |
| Next.js | Routing and rendering |
| HeroUI | Reusable UI components |
| Shadcn/UI | Customizable UI components |
| Node.js | Server-side JavaScript runtime |
| Express.js | HTTP server and REST API |
| MongoDB | Persistent data storage |
| Mongoose | Database modeling and validation |
| Better Auth | Authentication and session management |
| RBAC | Permission enforcement |
| SSLCOMMERZ | Local payment gateway integration |
| Stripe | Payment integration in test mode |
| AI API | AI-powered travel assistant |
| Vitest | Unit testing |
| Supertest | Backend API testing |
| Playwright | End-to-end testing |
| Git | Version control |
| GitHub | Remote repository hosting |

## 6. Frontend Architecture

### 6.1 Responsibilities

- Render application pages.
- Display train search results.
- Manage user interactions.
- Manage client-side state.
- Display available seats.
- Collect user input.
- Communicate with backend APIs.
- Display loading, success, empty and error states.

The frontend must not be trusted to enforce
critical business rules or payment verification.

### 6.2 Development Evolution

The frontend will evolve through the following stages:

1. Static HTML and CSS.
2. JavaScript interactivity.
3. React components and state management.
4. Tailwind CSS and UI components.
5. TypeScript integration.
6. Next.js migration.

Each stage will be tested before migration.

### 6.3 Planned Final Folder Structure

    frontend/
    |-- src/
    |   |-- app/
    |   |-- components/
    |   |-- features/
    |   |-- hooks/
    |   |-- lib/
    |   |-- types/
    |   |-- utils/
    |-- public/
    |-- package.json
    |-- package-lock.json
    |-- tsconfig.json
    |-- .env.example

### 6.4 Planned Pages

Public pages:

- Homepage
- Train search results
- Train details
- Login
- Registration
- About
- Help

Passenger pages:

- Seat selection
- Booking review
- Payment
- Booking confirmation
- My tickets
- Booking history
- User profile

Administrative pages:

- Dashboard
- Station management
- Train management
- Route management
- Trip management
- Booking management
- User management
- Payment monitoring

## 7. Backend Architecture

### 7.1 Responsibilities

- Receive HTTP requests.
- Validate incoming data.
- Authenticate users.
- Enforce authorization.
- Execute business logic.
- Communicate with the database.
- Manage booking transactions.
- Verify payments.
- Generate consistent API responses.
- Handle and log errors.

### 7.2 Modular Pattern

Each business module will contain the layers
required for its responsibilities.

Example:

    modules/
    |-- booking/
    |   |-- booking.route.ts
    |   |-- booking.controller.ts
    |   |-- booking.service.ts
    |   |-- booking.model.ts
    |   |-- booking.validation.ts
    |   |-- booking.interface.ts
    |   |-- booking.constant.ts

### 7.3 Layer Responsibilities

| Layer | Responsibility |
| --- | --- |
| Route | Define endpoints and middleware |
| Middleware | Authentication, authorization and validation |
| Controller | Handle request and response |
| Service | Execute business logic |
| Model | Define database structure and operations |
| Validation | Define input validation rules |
| Interface | Define TypeScript contracts |
| Constant | Store reusable domain constants |

Controllers should remain lightweight.

Business logic should primarily reside in services.

### 7.4 Planned Backend Structure

    backend/
    |-- src/
    |   |-- config/
    |   |-- modules/
    |   |   |-- auth/
    |   |   |-- user/
    |   |   |-- station/
    |   |   |-- train/
    |   |   |-- route/
    |   |   |-- coach/
    |   |   |-- trip/
    |   |   |-- inventory/
    |   |   |-- booking/
    |   |   |-- payment/
    |   |   |-- ticket/
    |   |   |-- admin/
    |   |   |-- ai/
    |   |   |-- notification/
    |   |-- middleware/
    |   |-- errors/
    |   |-- utils/
    |   |-- types/
    |   |-- app.ts
    |   |-- server.ts
    |-- tests/
    |-- package.json
    |-- package-lock.json
    |-- tsconfig.json
    |-- .env.example

### 7.5 Module Responsibilities

| Module | Responsibility |
| --- | --- |
| Auth | Registration, login and sessions |
| User | User profile management |
| Station | Railway station management |
| Train | Train information management |
| Route | Ordered station sequences |
| Coach | Coach and seat configuration |
| Trip | Date-specific train journeys |
| Inventory | Segment-based seat availability |
| Booking | Seat reservation and booking lifecycle |
| Payment | Payment initiation and verification |
| Ticket | E-ticket generation and verification |
| Admin | Administrative operations |
| AI | Travel assistant |
| Notification | Email and other notifications |

## 8. Request Lifecycle

A typical HTTP request follows this sequence:

    Client Request
          |
          v
    Express Router
          |
          v
    Required Middleware
          |
          v
    Request Validation
          |
          v
    Controller
          |
          v
    Service
          |
          v
    Model / Data Access
          |
          v
    MongoDB

The result travels back through the service
and controller to the client.

Error handling middleware manages unexpected errors.

Public endpoints do not require authentication
unless specified by their access policy.

## 9. API Architecture

The backend will expose versioned REST APIs.

Base path:

    /api/v1

HTTP methods:

- GET: Read resources.
- POST: Create resources or execute defined actions.
- PUT: Replace resources.
- PATCH: Partially update resources.
- DELETE: Delete resources where permitted.

Example endpoints:

    GET  /api/v1/stations
    GET  /api/v1/trips/search
    GET  /api/v1/trips/:id/seats
    POST /api/v1/bookings
    POST /api/v1/payments/initiate
    GET  /api/v1/bookings/me

### 9.1 Successful API Response

    {
      "success": true,
      "message": "Request successful",
      "data": {}
    }

### 9.2 Error API Response

    {
      "success": false,
      "message": "Request failed",
      "code": "VALIDATION_ERROR",
      "errors": []
    }

Detailed internal errors must not be exposed
to production clients.

## 10. Database Architecture

MongoDB will be used as the primary database.

Mongoose will manage application-domain schemas,
validation and database operations.

Better Auth will manage authentication-related
collections through its supported database adapter.

### 10.1 Planned Domain Collections

- users or authentication-managed user records
- stations
- trains
- routes
- coaches
- seats
- trips
- seat_allocations
- bookings
- payments
- tickets

Authentication session and account collections
will follow the selected authentication adapter.

### 10.2 Design Principles

- Use unique resource identifiers.
- Separate permanent train data from dated trips.
- Use references for shared entities.
- Embed closely related bounded data when appropriate.
- Use indexes for frequently executed queries.
- Use database transactions for related writes.
- Maintain booking and payment consistency.
- Store timestamps as database Date values.
- Store monetary amounts using integer minor units.
- Preserve historical booking information.

MongoDB transactions require an appropriate
replica set or supported sharded deployment.

## 11. Authentication Architecture

Better Auth will be used for authentication.

Planned authentication flow:

    User Registration
           |
           v
    Input Validation
           |
           v
    Secure Password Hashing
           |
           v
    User Account Creation

Login flow:

    Login Request
           |
           v
    Credential Verification
           |
           v
    Session Creation
           |
           v
    Secure Session Cookie
           |
           v
    Authenticated Requests

Session validation will occur on the backend.

Authentication cookies must be configured securely
for the selected deployment environment.

## 12. Authorization Architecture

Role-Based Access Control will enforce permissions.

Roles:

- PASSENGER
- STAFF
- ADMIN

| Resource | Passenger | Staff | Admin |
| --- | --- | --- | --- |
| Search trains | Yes | Yes | Yes |
| Create own booking | Yes | No | No |
| View own tickets | Yes | No | No |
| Verify tickets | No | Yes | Yes |
| View authorized passenger lists | No | Yes | Yes |
| Manage trains | No | No | Yes |
| Manage authorized schedules | No | Yes | Yes |
| Manage user roles | No | No | Yes |

Ownership checks must be performed in addition
to role checks.

A passenger must never gain access to another
passenger's booking simply by knowing its ID.

## 13. Booking Architecture

### 13.1 Booking Flow

    Search Trip
         |
         v
    Check Seat Availability
         |
         v
    Select Seats
         |
         v
    Backend Validation
         |
         v
    Atomic Temporary Reservation
         |
         v
    Create Pending Booking
         |
         v
    Initiate Payment
         |
         v
    Verify Payment
         |
         v
    Confirm Booking
         |
         v
    Generate E-ticket

### 13.2 Segment-Based Seat Allocation

A railway journey may contain multiple segments.

Example:

    Khulna -> Jashore -> Dhaka

A seat may be booked by different passengers
on non-overlapping segments of the same trip.

The allocation model must prevent overlapping
reservations of the same seat.

### 13.3 Concurrency Control

The system must prevent duplicate seat booking using:

- Atomic database operations.
- Compound unique indexes.
- Database transactions.
- Safe reclamation of expired reservations.

The seat allocation uniqueness constraint is:

    tripId + seatId + segmentIndex

Each occupied segment requires a unique allocation.

All required seat segments must be reserved
within a successful database transaction.

### 13.4 Temporary Seat Holds

The initial demo hold duration is five minutes.

Expired reservations must be safely released
or reclaimed before new allocation.

Expiration must be checked within the
authoritative booking workflow.

Database cleanup mechanisms are supplementary
and must not be relied on for immediate expiration.

### 13.5 Booking Status

Planned booking states:

- PENDING_PAYMENT
- CONFIRMED
- EXPIRED
- FAILED
- CANCELLED

Payment and refund lifecycle states will be
maintained separately.

Only permitted state transitions will be accepted.

## 14. Payment Architecture

Payment integrations:

- SSLCOMMERZ sandbox.
- Stripe test mode.

Payment flow:

    Pending Booking
           |
           v
    Backend Payment Initialization
           |
           v
    Payment Gateway
           |
           v
    Gateway Notification
           |
           v
    Server-side Verification
           |
           v
    Booking Confirmation
           |
           v
    Ticket Generation

Payment requirements:

- Calculate payable amount on the backend.
- Verify payment with the selected gateway.
- Validate transaction ID, currency and amount.
- Validate gateway signatures where applicable.
- Handle duplicate notifications idempotently.
- Handle failed and late payments.
- Reconcile payment and booking records.
- Never store raw payment card details.

Live payment processing is outside the initial scope.

## 15. AI Integration Architecture

The AI assistant will operate through the backend.

    User Question
         |
         v
    AI Service
         |
         v
    Intent Understanding
         |
         v
    Authorized Application Tools
         |
         v
    Train and Schedule Data
         |
         v
    Grounded Response

The AI assistant must not:

- Invent train schedules.
- Invent ticket availability.
- Invent ticket prices.
- Expose sensitive passenger information.
- Bypass booking or authorization rules.

AI-generated actions must pass the same
validation as normal application requests.

## 16. Security Architecture

Security controls will include:

- Secure password hashing.
- Session validation.
- Role-based authorization.
- Resource ownership validation.
- Backend input validation.
- Rate limiting.
- Secure HTTP headers.
- Restricted CORS configuration.
- CSRF protection where applicable.
- HTTPS in production.
- Environment variable management.
- Payment verification.
- Sensitive data redaction in logs.

Secrets must never be committed to Git.

## 17. Error Handling Architecture

A centralized error handling middleware
will process application errors.

Common HTTP status codes:

- 200: Successful request.
- 201: Resource created.
- 400: Invalid request.
- 401: Authentication required.
- 403: Access forbidden.
- 404: Resource not found.
- 409: Resource conflict.
- 429: Too many requests.
- 500: Internal server error.

Application errors should contain appropriate
status codes and consistent error messages.

Production responses must not expose stack traces,
database credentials or sensitive internal details.

## 18. Testing Architecture

### Unit Testing

Tools: Vitest.

Test examples:

- Fare calculation.
- Journey segment overlap.
- Booking status transitions.
- Input validation.
- Refund calculation.

### Integration Testing

Tools: Vitest and Supertest.

Test examples:

- API and database integration.
- Authentication and authorization.
- Booking transactions.
- Concurrent seat reservation.
- Payment notification processing.

### End-to-End Testing

Tool: Playwright.

Test examples:

- Registration and login.
- Train search.
- Seat selection.
- Booking review.
- Sandbox payment workflow.
- Ticket confirmation.

## 19. Deployment Architecture

Initial planned deployment:

    Client Browser
          |
          | HTTPS
          v
    Frontend Hosting
          |
          | HTTPS API Requests
          v
    Backend Hosting
          |
          | Secure Database Connection
          v
    Managed MongoDB Deployment

The specific hosting providers will be selected
during the deployment phase.

Development environments:

- Local Development
- Testing
- Staging
- Production

Each environment should have isolated credentials
and appropriate data separation.

## 20. Architecture Decision Records

### ADR-001: Modular Monolith

Decision:
Use a modular monolith for the backend.

Reason:
Reduce operational complexity while preserving
clear module boundaries.

### ADR-002: MongoDB and Mongoose

Decision:
Use MongoDB for persistent data and Mongoose
for application-domain modeling.

Reason:
Compatible with the selected MERN learning stack
and document-based data modeling.

### ADR-003: Separate Train and Trip

Decision:
Store permanent train information separately
from date-specific journeys.

Reason:
Each dated trip requires independent seat inventory.

### ADR-004: Segment-Based Allocation

Decision:
Allocate seats by trip, seat and journey segment.

Reason:
Allow non-overlapping passengers to reuse the same seat.

### ADR-005: Server-Side Payment Verification

Decision:
Confirm bookings only after verified payment.

Reason:
Frontend payment success messages are not trusted proof.

### ADR-006: Incremental Frontend Migration

Decision:
Begin with HTML, CSS and JavaScript before
migrating to React, TypeScript and Next.js.

Reason:
Learn foundational concepts before framework abstractions.

### ADR-007: Single Project Repository

Decision:
Maintain frontend, backend and documentation
in one Git repository.

Reason:
Simplify coordination and version control
for a solo developer.

## 21. Future Architecture Improvements

Potential improvements after the MVP:

- Redis caching.
- Background job queues.
- Real-time seat updates.
- Docker containerization.
- Automated CI/CD pipelines.
- Structured logging.
- Application monitoring.
- Load testing.
- Database backup automation.
- Service extraction when justified.

## 22. Known Limitations

- Initial railway information is simulated.
- No official Bangladesh Railway integration.
- Payment processing is initially sandbox-only.
- Production traffic capacity is not yet measured.
- Authentication configuration requires implementation review.
- Database design requires concurrency testing.
- Hosting providers are not yet finalized.

## 23. Document Maintenance

This architecture document is a living document.

Architecture decisions must be reviewed as the
project evolves.

Changes should be documented, tested and committed
to version control.
