# RailBD - API Design Document

## 1. Document Information

- Project: RailBD
- Document Version: 1.0
- Status: Initial Design
- API Architecture: REST
- API Version: v1
- Data Format: JSON
- Backend: Node.js, Express.js, TypeScript
- Database: MongoDB
- Authentication: Better Auth

## 2. API Design Objectives

- Establish consistent communication between frontend and backend.
- Define predictable request and response structures.
- Maintain secure authentication and authorization.
- Support reliable booking and payment workflows.
- Prevent duplicate seat reservations.
- Support future API versioning.
- Provide meaningful error responses.
- Simplify frontend and backend integration.

## 3. Base URL

Local development:

    http://localhost:5000/api/v1

Production:

    To be determined during deployment.

Authentication routes will follow the supported
Better Auth integration conventions.

## 4. API Design Conventions

- Use nouns to identify resources.
- Use plural resource names.
- Use lowercase URL paths.
- Use HTTP methods according to their semantics.
- Use camelCase for JSON properties.
- Use ISO 8601 for timestamps.
- Store monetary amounts in integer minor units.
- Use BDT as the default currency.
- Return appropriate HTTP status codes.
- Validate all incoming requests.
- Enforce permissions on protected endpoints.

## 5. Standard HTTP Methods

| Method | Purpose |
| --- | --- |
| GET | Retrieve resources |
| POST | Create resources or execute defined actions |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource where permitted |

GET requests must not modify application state.

## 6. Standard Response Format

### 6.1 Successful Response

    {
      "success": true,
      "message": "Request successful",
      "data": {}
    }

### 6.2 Error Response

    {
      "success": false,
      "message": "Request failed",
      "code": "VALIDATION_ERROR",
      "errors": []
    }

### 6.3 Paginated Response

    {
      "success": true,
      "data": [],
      "meta": {
        "page": 1,
        "limit": 20,
        "total": 100,
        "totalPages": 5
      }
    }

The data envelope applies to normal application APIs.

Authentication endpoints, payment webhooks,
and file downloads may require different formats.

## 7. HTTP Status Codes

| Code | Meaning |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Authentication Required |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

A 204 response must not contain a response body.

## 8. Authentication and Authorization

Authentication will be managed using Better Auth.

Planned authentication capabilities:

- Email and password registration.
- Login.
- Logout.
- Session retrieval.
- Password reset.
- Email verification.

Authentication endpoints will be finalized
during Better Auth integration.

### 8.1 Access Levels

- PUBLIC
- AUTHENTICATED
- PASSENGER
- STAFF
- ADMIN
- VERIFIED_GATEWAY

VERIFIED_GATEWAY is a payment notification
verification mechanism, not a user role.

### 8.2 Authorization Rules

- Public registration creates PASSENGER accounts.
- Users cannot assign themselves privileged roles.
- Protected endpoints require valid authentication.
- Administrative endpoints require appropriate permissions.
- Passenger bookings require ownership verification.
- Payment notifications require gateway verification.

## 9. Station API

### 9.1 List Stations

Method: GET

Endpoint:

    /api/v1/stations

Access: PUBLIC

Query parameters:

| Parameter | Type | Required |
| --- | --- | --- |
| search | String | No |
| district | String | No |
| page | Integer | No |
| limit | Integer | No |

Example:

    GET /api/v1/stations?search=Khulna

Response: 200 OK

    {
      "success": true,
      "data": [
        {
          "id": "station_01",
          "name": "Khulna",
          "nameBn": "Khulna",
          "code": "KHL",
          "district": "Khulna"
        }
      ]
    }

### 9.2 Get Station Details

Method: GET

Endpoint:

    /api/v1/stations/:id

Access: PUBLIC

Errors:

- 400 INVALID_ID
- 404 STATION_NOT_FOUND

### 9.3 Create Station

Method: POST

Endpoint:

    /api/v1/admin/stations

Access: ADMIN

Request body:

    {
      "name": "Khulna",
      "code": "KHL",
      "district": "Khulna",
      "division": "Khulna"
    }

Validation:

- Name is required.
- Station code must be unique.
- District is required.
- Input must satisfy the request schema.

Response: 201 Created

Errors:

- 400 VALIDATION_ERROR
- 401 AUTHENTICATION_REQUIRED
- 403 ACCESS_DENIED
- 409 STATION_CODE_EXISTS

### 9.4 Update Station

    PATCH /api/v1/admin/stations/:id

Access: ADMIN

### 9.5 Deactivate Station

    PATCH /api/v1/admin/stations/:id/status

Access: ADMIN

Historical booking references must be preserved.

## 10. Train API

### 10.1 List Trains

    GET /api/v1/trains

Access: PUBLIC

Supported filters:

- search
- trainType
- page
- limit

### 10.2 Train Details

    GET /api/v1/trains/:id

Access: PUBLIC

### 10.3 Create Train

    POST /api/v1/admin/trains

Access: ADMIN

Request body:

    {
      "name": "Chitra Express",
      "trainNumber": "763",
      "trainType": "INTERCITY"
    }

Validation:

- Train name is required.
- Train number must be unique.
- Train type must be supported.

Response: 201 Created

### 10.4 Update Train

    PATCH /api/v1/admin/trains/:id

Access: ADMIN

### 10.5 Change Train Status

    PATCH /api/v1/admin/trains/:id/status

Access: ADMIN

Confirmed bookings must not be silently invalidated.

## 11. Route API

### 11.1 List Routes

    GET /api/v1/routes

Access: PUBLIC

### 11.2 Route Details

    GET /api/v1/routes/:id

Access: PUBLIC

### 11.3 Create Route

    POST /api/v1/admin/routes

Access: ADMIN

Request body:

    {
      "name": "Khulna to Dhaka",
      "stops": [
        {
          "stationId": "station_01",
          "sequence": 0,
          "distanceKm": 0
        },
        {
          "stationId": "station_02",
          "sequence": 1,
          "distanceKm": 60
        }
      ]
    }

Validation:

- At least two stops are required.
- All referenced stations must exist.
- Stop sequences must be valid.
- Distances must not decrease.

Published route versions must remain consistent.

## 12. Coach and Seat API

Administrative endpoints:

    GET  /api/v1/admin/trains/:id/coaches
    POST /api/v1/admin/trains/:id/coaches
    PATCH /api/v1/admin/coaches/:id
    GET  /api/v1/admin/coaches/:id/seats
    POST /api/v1/admin/coaches/:id/seats

Access: ADMIN

Rules:

- Coach codes must be unique within a train.
- Seat numbers must be unique within a coach.
- Seat classes must be supported.
- Published trip configurations must be protected.

## 13. Trip API

### 13.1 Search Trips

Method: GET

Endpoint:

    /api/v1/trips/search

Access: PUBLIC

Query parameters:

| Parameter | Type | Required |
| --- | --- | --- |
| from | Station code | Yes |
| to | Station code | Yes |
| date | YYYY-MM-DD | Yes |
| seatClass | String | No |
| page | Integer | No |
| limit | Integer | No |

Example request:

    GET /api/v1/trips/search?from=KHL&to=DHK&date=2027-01-15

Validation:

- Departure and destination must exist.
- Departure and destination must differ.
- Departure must precede destination.
- Journey date must be valid.
- The requested boarding time must not be in the past.

Example response:

    {
      "success": true,
      "data": [
        {
          "tripId": "trip_01",
          "trainName": "Chitra Express",
          "trainNumber": "763",
          "departureStation": "Khulna",
          "arrivalStation": "Dhaka",
          "departureAt": "2027-01-15T06:15:00+06:00",
          "arrivalAt": "2027-01-15T14:30:00+06:00",
          "classes": [
            {
              "seatClass": "SNIGDHA",
              "availableSeats": 24,
              "fareAmount": 85000,
              "currency": "BDT"
            }
          ]
        }
      ]
    }

All sample schedules and fares are illustrative.

No matching trips:

    {
      "success": true,
      "data": []
    }

An empty search result is not a server error.

### 13.2 Trip Details

    GET /api/v1/trips/:id

Access: PUBLIC

### 13.3 Create Trip

    POST /api/v1/admin/trips

Access: ADMIN

The server must validate the train, route,
schedule, coach configuration and fare data.

### 13.4 Update Trip

    PATCH /api/v1/admin/trips/:id

Access: ADMIN or appropriately authorized STAFF.

Changes affecting confirmed bookings require
a controlled operational workflow.

## 14. Seat Availability API

Method: GET

Endpoint:

    /api/v1/trips/:id/seats

Access: PUBLIC

Required query parameters:

- from
- to

Optional parameters:

- seatClass
- coachCode

Example:

    GET /api/v1/trips/trip_01/seats?from=KHL&to=DHK&seatClass=SNIGDHA

Example response:

    {
      "success": true,
      "data": {
        "tripId": "trip_01",
        "fromSequence": 0,
        "toSequence": 3,
        "coaches": [
          {
            "coachCode": "A",
            "seatClass": "SNIGDHA",
            "seats": [
              {
                "seatId": "seat_01",
                "seatNumber": "A1",
                "status": "AVAILABLE",
                "fareAmount": 85000
              },
              {
                "seatId": "seat_02",
                "seatNumber": "A2",
                "status": "UNAVAILABLE"
              }
            ]
          }
        ],
        "currency": "BDT"
      }
    }

Availability must be calculated using:

- Trip identity.
- Published seat configuration.
- Required journey segments.
- Confirmed seat allocations.
- Active temporary seat holds.

The response is a snapshot, not a guarantee
that the seat will remain available.

Other passengers' identities must not be exposed.

## 15. Booking API

### 15.1 Create Booking

Method: POST

Endpoint:

    /api/v1/bookings

Access: PASSENGER

Required header:

    Idempotency-Key: unique-client-generated-key

Request body:

    {
      "tripId": "trip_01",
      "fromStationId": "station_01",
      "toStationId": "station_03",
      "passengers": [
        {
          "passengerName": "Demo Passenger",
          "seatId": "seat_01"
        }
      ]
    }

The user identity is obtained from the
authenticated session, not from the request body.

Server workflow:

1. Validate authenticated user.
2. Validate request body.
3. Validate trip and journey eligibility.
4. Check requested seats.
5. Calculate authoritative fare.
6. Check idempotency key.
7. Begin database transaction.
8. Acquire required seat allocations.
9. Create pending booking.
10. Commit the transaction.
11. Return booking and expiration details.

Example response: 201 Created

    {
      "success": true,
      "message": "Seats temporarily reserved",
      "data": {
        "bookingId": "booking_01",
        "bookingNumber": "RBD-10001",
        "status": "PENDING_PAYMENT",
        "totalAmount": 85000,
        "currency": "BDT",
        "expiresAt": "2027-01-10T10:05:00+06:00"
      }
    }

Possible errors:

- 400 VALIDATION_ERROR
- 400 INVALID_JOURNEY
- 400 SEAT_LIMIT_EXCEEDED
- 401 AUTHENTICATION_REQUIRED
- 403 ACCESS_DENIED
- 404 TRIP_NOT_FOUND
- 409 SEAT_UNAVAILABLE
- 409 IDEMPOTENCY_CONFLICT
- 409 TRIP_NOT_BOOKABLE

### 15.2 My Bookings

    GET /api/v1/bookings/me

Access: PASSENGER

Optional filters:

- status
- page
- limit

Only bookings belonging to the authenticated
passenger may be returned.

### 15.3 Booking Details

    GET /api/v1/bookings/:id

Access: Booking owner or authorized administrator.

### 15.4 Cancel Booking

    POST /api/v1/bookings/:id/cancel

Access: Booking owner or authorized administrator.

Request body:

    {
      "reason": "Journey plan changed"
    }

Rules:

- Verify booking ownership.
- Validate cancellation eligibility.
- Calculate refund amount on the backend.
- Release eligible seat allocations.
- Update ticket status.
- Record cancellation.
- Initiate refund where applicable.

Cancellation and refund are separate operations.

## 16. Payment API

### 16.1 Initiate Payment

Method: POST

Endpoint:

    /api/v1/payments/initiate

Access: PASSENGER

Request body:

    {
      "bookingId": "booking_01",
      "gateway": "SSLCOMMERZ"
    }

Server responsibilities:

- Verify booking ownership.
- Check booking status.
- Check seat hold expiration.
- Retrieve authoritative payable amount.
- Create or reuse an eligible payment attempt.
- Initialize the payment gateway.

Example response:

    {
      "success": true,
      "data": {
        "paymentId": "payment_01",
        "gateway": "SSLCOMMERZ",
        "paymentUrl": "https://example.invalid/payment"
      }
    }

The payment URL above is illustrative.

Actual payment initialization requires
valid sandbox merchant configuration.

### 16.2 Payment Notification

Proposed gateway-specific endpoints:

    POST /api/v1/payments/webhooks/sslcommerz
    POST /api/v1/payments/webhooks/stripe

Access: VERIFIED_GATEWAY

Requirements:

- Verify notification authenticity.
- Use gateway-specific validation mechanisms.
- Preserve raw request data where required.
- Validate transaction identity.
- Validate amount and currency.
- Prevent duplicate processing.
- Confirm eligible booking atomically.
- Reconcile late or duplicate payments.

A payment notification is not trusted
until server-side verification succeeds.

Gateway-specific request and acknowledgment
formats will be finalized during integration.

### 16.3 Payment Status

    GET /api/v1/payments/:id

Access: Payment owner or authorized administrator.

### 16.4 Refund Request

    POST /api/v1/admin/payments/:id/refunds

Access: ADMIN with refund permission.

Rules:

- Refund eligibility must be validated.
- Refund amount must not exceed eligible payment.
- Repeated requests must be handled idempotently.
- Refund status must be verified.

## 17. Ticket API

### 17.1 Ticket Details

    GET /api/v1/tickets/:id

Access: Ticket owner or authorized administrator.

### 17.2 My Tickets

    GET /api/v1/tickets/me

Access: PASSENGER

### 17.3 Download Ticket

    GET /api/v1/tickets/:id/download

Access: Ticket owner or authorized administrator.

Response format:

    Content-Type: application/pdf

Tickets are issued only for confirmed bookings.

### 17.4 Verify Ticket

    POST /api/v1/tickets/verify

Access: Authorized STAFF or ADMIN.

Request body:

    {
      "verificationToken": "opaque-demo-token"
    }

Example response:

    {
      "success": true,
      "data": {
        "valid": true,
        "ticketNumber": "RBD-TKT-10001",
        "status": "ISSUED",
        "seatNumber": "A1"
      }
    }

Verification must not expose unnecessary
passenger information.

## 18. User API

### 18.1 Current User Profile

    GET /api/v1/users/me

Access: AUTHENTICATED

### 18.2 Update Profile

    PATCH /api/v1/users/me

Access: AUTHENTICATED

Allowed fields may include:

- name
- phone

Users cannot directly modify their role,
account status or authentication identifiers.

### 18.3 Administrative User Management

    GET /api/v1/admin/users
    GET /api/v1/admin/users/:id
    PATCH /api/v1/admin/users/:id/role
    PATCH /api/v1/admin/users/:id/status

Access: ADMIN with appropriate permissions.

Role changes must be audited.

## 19. Staff API

    GET /api/v1/staff/trips/:id/passengers

Access: Authorized STAFF or ADMIN.

Requirements:

- Validate staff access to the requested trip.
- Limit exposed passenger information.
- Record sensitive administrative operations.

## 20. Admin Dashboard API

    GET /api/v1/admin/dashboard
    GET /api/v1/admin/bookings
    GET /api/v1/admin/payments
    GET /api/v1/admin/analytics

Access: ADMIN with appropriate permissions.

Dashboard metrics may include:

- Total trains.
- Total scheduled trips.
- Confirmed bookings.
- Pending bookings.
- Cancelled bookings.
- Verified payments.
- Seat occupancy.
- Revenue from settled payments.

Financial metrics must distinguish
successful payments from pending transactions.

## 21. AI Assistant API

Method: POST

Endpoint:

    /api/v1/ai/chat

Access: AUTHENTICATED

Request body:

    {
      "message": "Show available trains from Khulna to Dhaka"
    }

Example response:

    {
      "success": true,
      "data": {
        "reply": "Matching journeys are available in the demo inventory.",
        "trips": []
      }
    }

Requirements:

- Use authorized application data.
- Do not invent schedules or fares.
- Apply message length limits.
- Apply rate limits.
- Protect sensitive passenger information.
- Validate any proposed booking actions.

AI responses are not authoritative
booking or payment confirmations.

## 22. Health Check API

    GET /health

Access: PUBLIC

Example response:

    {
      "status": "ok"
    }

Public health responses must not expose
credentials or internal infrastructure details.

## 23. Pagination, Filtering and Sorting

Default pagination:

- page: 1
- limit: 20
- maximum limit: 100

Example:

    GET /api/v1/admin/bookings?page=2&limit=20&status=CONFIRMED

Sorting:

    sort=createdAt
    order=desc

Only allowlisted sorting and filtering fields
may be accepted.

The backend must validate all query parameters.

## 24. Request Validation

Validation categories:

- Required fields.
- Data types.
- String length.
- Allowed enum values.
- Resource identifiers.
- Date formats.
- Numeric ranges.
- Entity existence.
- Business rule consistency.
- Resource ownership.

Unknown or unauthorized fields must be rejected
or safely removed according to the endpoint schema.

Never pass arbitrary request objects directly
into database filters or updates.

## 25. Application Error Codes

| Code | Meaning |
| --- | --- |
| VALIDATION_ERROR | Invalid request data |
| AUTHENTICATION_REQUIRED | Valid session required |
| ACCESS_DENIED | Insufficient permission |
| INVALID_ID | Invalid resource identifier |
| STATION_NOT_FOUND | Station does not exist |
| TRAIN_NOT_FOUND | Train does not exist |
| TRIP_NOT_FOUND | Trip does not exist |
| INVALID_JOURNEY | Invalid journey segment |
| TRIP_NOT_BOOKABLE | Trip cannot be booked |
| SEAT_UNAVAILABLE | Requested seat is occupied |
| SEAT_LIMIT_EXCEEDED | Too many requested seats |
| BOOKING_NOT_FOUND | Booking does not exist |
| BOOKING_EXPIRED | Reservation has expired |
| INVALID_BOOKING_STATE | Invalid status transition |
| PAYMENT_FAILED | Payment unsuccessful |
| PAYMENT_MISMATCH | Payment details do not match |
| IDEMPOTENCY_CONFLICT | Reused key with different input |
| RATE_LIMIT_EXCEEDED | Request limit exceeded |
| INTERNAL_ERROR | Unexpected server error |

## 26. Idempotency Strategy

Idempotency prevents repeated requests from
creating unintended duplicate operations.

Critical operations:

- Booking creation.
- Payment initialization.
- Payment notification processing.
- Refund creation.
- Ticket issuance.

Booking creation uses an Idempotency-Key header.

The backend should associate the key with:

- Authenticated user.
- Operation type.
- Request fingerprint.
- Original operation result.

Same key and same request:

    Return the existing operation result.

Same key and different request:

    Return 409 IDEMPOTENCY_CONFLICT.

Concurrent requests using the same key
must be handled safely.

## 27. API Security

Required security controls:

- HTTPS in production.
- Secure session management.
- Authentication middleware.
- Role-based access control.
- Resource ownership checks.
- Request schema validation.
- Rate limiting.
- Restricted CORS configuration.
- CSRF protection where applicable.
- Safe database query construction.
- Secure payment verification.
- Sensitive information redaction.
- Centralized error handling.

Frontend validation is supplementary.

The backend remains authoritative.

## 28. API Testing Strategy

Unit tests:

- Fare calculation.
- Input validation.
- Segment overlap detection.
- Booking status transitions.

Integration tests:

- Station and train endpoints.
- Train search filtering.
- Seat availability queries.
- Authentication and authorization.
- Booking transaction rollback.
- Concurrent seat reservation.
- Idempotency handling.
- Payment verification.
- Ticket ownership protection.

End-to-end tests:

- Register and log in.
- Search trains.
- Select seats.
- Reserve seats.
- Complete sandbox payment.
- Receive confirmed ticket.

## 29. API Documentation Strategy

Initial documentation:

- Markdown API contracts.
- Request and response examples.
- Error codes.
- Access requirements.

Implementation phase:

- OpenAPI specification.
- Swagger UI or equivalent API reference.
- API testing collection.
- Automated contract validation where practical.

## 30. Known Limitations

- All sample resource identifiers are illustrative.
- Actual MongoDB identifiers will follow schema definitions.
- Sample schedules and fares are simulated.
- Authentication endpoints are not finalized.
- Gateway-specific payment contracts require verification.
- Rate limits require testing and configuration.
- Performance has not been measured.
- No official Bangladesh Railway API is integrated.

## 31. Document Maintenance

This document defines the initial API contracts.

Changes to endpoints, request schemas,
response formats and access requirements
must be documented before implementation.

API implementation and automated tests
must remain consistent with this document.
