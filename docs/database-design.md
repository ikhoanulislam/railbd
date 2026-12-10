# RailBD - Database Design Document

## 1. Document Information

- Project: RailBD
- Document Version: 1.0
- Status: Initial Design
- Database: MongoDB
- ODM: Mongoose
- Database Architecture: Document-Oriented
- Related Documents: PRD.md, architecture.md

## 2. Database Design Objectives

- Maintain data integrity.
- Prevent duplicate seat reservations.
- Support segment-based railway booking.
- Maintain consistent entity relationships.
- Support efficient train searches.
- Preserve booking and payment history.
- Protect sensitive passenger information.
- Support future application scalability.

## 3. Database Naming Conventions

- Database name: railbd
- Collection names: lowercase and plural.
- Field names: camelCase.
- Status values: UPPER_SNAKE_CASE.
- Domain document identifiers: MongoDB ObjectId.
- Authentication identifiers: adapter-defined types.
- Timestamps: MongoDB Date.
- Monetary amounts: integer minor units.
- Default currency: BDT.
- Application timezone: Asia/Dhaka.
- Stored timestamps: UTC.

For example, BDT 850.00 is stored as 85000 minor units.

## 4. Database Collections

| Collection | Responsibility |
| --- | --- |
| users | User identity and profile |
| sessions | Authentication sessions |
| accounts | Authentication accounts |
| verifications | Authentication verification |
| stations | Railway station information |
| trains | Permanent train information |
| routes | Ordered station sequences |
| coaches | Train coach configurations |
| seats | Individual seat configurations |
| trips | Date-specific railway journeys |
| seat_allocations | Segment-based seat reservations |
| bookings | Passenger booking records |
| payments | Payment transaction records |
| tickets | Confirmed travel documents |
| refunds | Refund transaction records |
| audit_logs | Important administrative activities |

Authentication collection names and schemas will
follow the selected Better Auth database adapter.

## 5. Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ BOOKING : creates
    USER ||--o{ SESSION : maintains

    TRAIN ||--o{ COACH : contains
    COACH ||--o{ SEAT : contains

    TRAIN ||--o{ TRIP : operates
    ROUTE ||--o{ TRIP : defines
    ROUTE }o--o{ STATION : includes

    TRIP ||--o{ BOOKING : receives
    TRIP ||--o{ SEAT_ALLOCATION : contains

    SEAT ||--o{ SEAT_ALLOCATION : allocated

    BOOKING ||--o{ SEAT_ALLOCATION : reserves
    BOOKING ||--o{ PAYMENT : has
    BOOKING ||--o{ TICKET : generates

    SEAT ||--o{ TICKET : assigned
    PAYMENT ||--o{ REFUND : receives
```

This diagram represents logical relationships.
MongoDB does not automatically enforce foreign keys.

## 6. Common Schema Conventions

Domain collections should contain:

| Field | Type | Description |
| --- | --- | --- |
| _id | ObjectId | Unique document identifier |
| createdAt | Date | Creation timestamp |
| updatedAt | Date | Last modification timestamp |

Additional fields will be defined according
to each collection's responsibility.

## 7. Collection Schemas

### 7.1 User

Authentication identity is managed by Better Auth.

Application-specific fields:

| Field | Type | Constraint |
| --- | --- | --- |
| id | Adapter-defined | Unique |
| name | String | Required |
| email | String | Required, unique |
| emailVerified | Boolean | Default false |
| phone | String | Optional |
| role | String | Default PASSENGER |
| isActive | Boolean | Default true |

Allowed roles:

- PASSENGER
- STAFF
- ADMIN

Rules:

- Public registration creates PASSENGER accounts.
- Users cannot assign themselves privileged roles.
- Passwords must never be stored as plain text.
- Authentication credentials are managed by Better Auth.
- User identity references must match the adapter ID type.

### 7.2 Station

Collection: stations

| Field | Type | Constraint |
| --- | --- | --- |
| _id | ObjectId | Unique |
| name | String | Required |
| nameBn | String | Optional |
| code | String | Required, unique |
| district | String | Required |
| division | String | Optional |
| isActive | Boolean | Default true |

Example:

    {
      "name": "Khulna",
      "nameBn": "খুলনা",
      "code": "KHL",
      "district": "Khulna",
      "division": "Khulna",
      "isActive": true
    }

Indexes:

- Unique index on code.
- Search index on station names as needed.

Referenced stations should not be physically deleted
when they are associated with historical records.

### 7.3 Train

Collection: trains

| Field | Type | Constraint |
| --- | --- | --- |
| _id | ObjectId | Unique |
| name | String | Required |
| nameBn | String | Optional |
| trainNumber | String | Required, unique |
| trainType | String | Required |
| isActive | Boolean | Default true |

Allowed train types:

- INTERCITY
- MAIL
- EXPRESS
- COMMUTER
- LOCAL

Example:

    {
      "name": "Chitra Express",
      "trainNumber": "763",
      "trainType": "INTERCITY",
      "isActive": true
    }

Permanent train information must not contain
global seat availability.

Availability belongs to individual trips.

### 7.4 Route

Collection: routes

| Field | Type | Constraint |
| --- | --- | --- |
| _id | ObjectId | Unique |
| name | String | Required |
| version | Number | Required |
| stops | Array | Minimum two stops |
| isActive | Boolean | Default true |

Embedded stop structure:

| Field | Type | Description |
| --- | --- | --- |
| stationId | ObjectId | Station reference |
| sequence | Number | Ordered stop position |
| distanceKm | Number | Distance from route origin |

Example:

    {
      "name": "Khulna to Dhaka",
      "version": 1,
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
        },
        {
          "stationId": "station_03",
          "sequence": 2,
          "distanceKm": 300
        }
      ]
    }

Rules:

- Stop sequences must be ordered and unique.
- Distance must not decrease between stops.
- Referenced stations must exist.
- Published routes must remain historically consistent.
- Route changes should create a new version when needed.

The example route and distances are illustrative.

### 7.5 Coach

Collection: coaches

| Field | Type | Constraint |
| --- | --- | --- |
| _id | ObjectId | Unique |
| trainId | ObjectId | Train reference |
| coachCode | String | Required |
| seatClass | String | Required |
| totalSeats | Number | Positive integer |
| isActive | Boolean | Default true |

Example seat classes:

- SHOVAN
- SHOVAN_CHAIR
- SNIGDHA
- FIRST_SEAT
- FIRST_BERTH
- AC_SEAT
- AC_BERTH

Unique compound index:

    trainId + coachCode

Coach configurations used by published trips must
not be changed in a way that breaks existing bookings.

### 7.6 Seat

Collection: seats

| Field | Type | Constraint |
| --- | --- | --- |
| _id | ObjectId | Unique |
| coachId | ObjectId | Coach reference |
| seatNumber | String | Required |
| seatType | String | Required |
| row | Number | Positive integer |
| column | Number | Positive integer |
| isActive | Boolean | Default true |

Allowed seat types:

- WINDOW
- AISLE
- MIDDLE
- OTHER

Unique compound index:

    coachId + seatNumber

A seat document defines physical seat identity.
It must not contain a global booked Boolean.

### 7.7 Trip

Collection: trips

| Field | Type | Constraint |
| --- | --- | --- |
| _id | ObjectId | Unique |
| trainId | ObjectId | Train reference |
| routeId | ObjectId | Route version reference |
| journeyDate | String | YYYY-MM-DD |
| departureAt | Date | Required |
| arrivalAt | Date | Required |
| stops | Array | Published schedule snapshot |
| coachSnapshot | Array | Published coach configuration |
| fareSnapshot | Array | Published segment fares |
| status | String | Default SCHEDULED |

Each trip stop contains:

- stationId
- sequence
- arrivalAt
- departureAt

Allowed statuses:

- SCHEDULED
- BOARDING
- DEPARTED
- COMPLETED
- CANCELLED

Indexes:

- trainId + journeyDate
- stops.stationId + departureAt
- status + departureAt

For the initial MVP, assume one departure
per train per operating date.

A unique trainId + journeyDate index can
enforce this initial assumption.

If multiple departures are introduced,
the trip identity constraint must be revised.

Rules:

- Arrival must occur after departure.
- Every trip has independent seat inventory.
- Published trip data must preserve route order.
- Existing bookings must survive later schedule changes.
- Journey eligibility depends on boarding stop time.

### 7.8 Seat Allocation

Collection: seat_allocations

This collection controls segment-based seat ownership.

| Field | Type | Constraint |
| --- | --- | --- |
| _id | ObjectId | Unique |
| tripId | ObjectId | Trip reference |
| seatId | ObjectId | Seat reference |
| segmentIndex | Number | Non-negative integer |
| bookingId | ObjectId | Booking reference |
| status | String | Required |
| expiresAt | Date | Required for HELD |

Allocation statuses:

- HELD
- CONFIRMED

Critical unique compound index:

    tripId + seatId + segmentIndex

Example:

    {
      "tripId": "trip_01",
      "seatId": "seat_01",
      "segmentIndex": 0,
      "bookingId": "booking_01",
      "status": "HELD",
      "expiresAt": "2027-01-15T00:05:00Z"
    }

Rules:

- A seat can have only one allocation per trip segment.
- Expired holds must be safely reclaimed.
- Confirmed allocations must not expire automatically.
- Cancellation releases relevant allocations.
- Historical information is retained in booking records.
- Multi-segment allocation requires a transaction.

### 7.9 Booking

Collection: bookings

| Field | Type | Constraint |
| --- | --- | --- |
| _id | ObjectId | Unique |
| bookingNumber | String | Required, unique |
| userId | Auth ID type | User reference |
| tripId | ObjectId | Trip reference |
| fromStationId | ObjectId | Station reference |
| toStationId | ObjectId | Station reference |
| fromSequence | Number | Required |
| toSequence | Number | Required |
| passengers | Array | Required |
| totalAmount | Number | Integer minor units |
| currency | String | Default BDT |
| status | String | Default PENDING_PAYMENT |
| expiresAt | Date | Hold expiration |
| confirmedAt | Date | Optional |
| cancelledAt | Date | Optional |
| idempotencyKey | String | Required for booking creation |
| journeySnapshot | Object | Historical journey information |

Embedded passenger structure:

- passengerName
- seatId
- seatNumber
- coachCode
- seatClass
- fareAmount

Allowed booking statuses:

- PENDING_PAYMENT
- CONFIRMED
- EXPIRED
- FAILED
- CANCELLED

Indexes:

- Unique bookingNumber.
- userId + createdAt.
- tripId + status.
- status + expiresAt.
- Unique userId + idempotencyKey.

Rules:

- A booking belongs to one passenger account.
- Booking can include multiple passengers.
- Maximum four seats per booking for the demo.
- Fare must be calculated by the backend.
- Booking data must preserve historical information.
- Status transitions must follow business rules.

### 7.10 Payment

Collection: payments

| Field | Type | Constraint |
| --- | --- | --- |
| _id | ObjectId | Unique |
| bookingId | ObjectId | Booking reference |
| gateway | String | Required |
| transactionId | String | Internal unique ID |
| gatewayTransactionId | String | Optional initially |
| amount | Number | Integer minor units |
| currency | String | Required |
| status | String | Default PENDING |
| verifiedAt | Date | Optional |
| failureReason | String | Optional |

Allowed gateways:

- SSLCOMMERZ
- STRIPE

Allowed payment statuses:

- PENDING
- PROCESSING
- SUCCEEDED
- FAILED
- CANCELLED

Indexes:

- Unique transactionId.
- bookingId + createdAt.
- gateway + gatewayTransactionId, unique
  when a gateway transaction ID exists.

Rules:

- A booking may have multiple payment attempts.
- Only one successful payment should settle a booking.
- Duplicate successful payments require reconciliation.
- Gateway notifications must be verified.
- Payment amount and currency must match booking data.
- Raw card information must never be stored.
- Refunds are maintained as separate records.

### 7.11 Ticket

Collection: tickets

| Field | Type | Constraint |
| --- | --- | --- |
| _id | ObjectId | Unique |
| ticketNumber | String | Required, unique |
| bookingId | ObjectId | Booking reference |
| tripId | ObjectId | Trip reference |
| seatId | ObjectId | Seat reference |
| passengerName | String | Required |
| verificationToken | String | Unique opaque token |
| status | String | Default ISSUED |
| issuedAt | Date | Required |

Allowed ticket statuses:

- ISSUED
- VERIFIED
- CANCELLED

Indexes:

- Unique ticketNumber.
- Unique verificationToken.
- Unique bookingId + seatId.

Rules:

- Tickets require confirmed bookings.
- One ticket is issued per booked passenger seat.
- Repeated payment notifications must not issue duplicates.
- Cancelled tickets must fail verification.
- QR codes must not expose unnecessary personal data.
- Ticket verification must check current server-side status.

### 7.12 Refund

Collection: refunds

| Field | Type | Constraint |
| --- | --- | --- |
| _id | ObjectId | Unique |
| paymentId | ObjectId | Payment reference |
| bookingId | ObjectId | Booking reference |
| amount | Number | Integer minor units |
| reason | String | Required |
| status | String | Default PENDING |
| refundReference | String | Unique internal reference |
| gatewayRefundId | String | Optional initially |
| processedAt | Date | Optional |

Allowed refund statuses:

- PENDING
- PROCESSING
- SUCCEEDED
- FAILED

Rules:

- Refunds cannot exceed the eligible paid amount.
- Repeated requests must not create duplicate refunds.
- Refund status must be verified with the gateway.

### 7.13 Audit Log

Collection: audit_logs

| Field | Type | Description |
| --- | --- | --- |
| _id | ObjectId | Unique identifier |
| actorId | Auth ID type | Responsible user |
| action | String | Performed action |
| entityType | String | Affected entity type |
| entityId | String | Affected resource ID |
| metadata | Object | Safe contextual information |
| createdAt | Date | Event timestamp |

Important events:

- User role changes.
- Train or schedule changes.
- Booking cancellation.
- Payment reconciliation.
- Refund approval.

Passwords, session tokens and payment secrets
must never be included in audit logs.

## 8. Embedding and Referencing Strategy

### Embedded Data

- Route stops.
- Published trip schedule.
- Trip coach and fare snapshots.
- Booking passenger information.
- Historical journey snapshots.

Embedding is selected for bounded data
that is normally read together.

### Referenced Data

- User and bookings.
- Train and coaches.
- Coach and seats.
- Train and trips.
- Booking and payments.
- Booking and tickets.

Referencing is selected for independent entities
with separate lifecycles or shared usage.

## 9. Segment-Based Seat Allocation

Example route:

    Station A -> Station B -> Station C -> Station D

Segment indexes:

    A -> B = 0
    B -> C = 1
    C -> D = 2

Journey intervals use the convention:

    [startSequence, endSequence)

Examples:

| Journey | Required Segments |
| --- | --- |
| A to B | 0 |
| A to C | 0, 1 |
| A to D | 0, 1, 2 |
| B to D | 1, 2 |
| C to D | 2 |

Overlap condition:

    startA < endB AND endA > startB

If passenger A books seat A1 from A to C,
the seat is occupied on segments 0 and 1.

Passenger B can book the same seat from C to D
because segment 2 does not overlap.

## 10. Seat Availability Algorithm

1. Retrieve the requested trip.
2. Validate departure and destination stops.
3. Determine their route sequences.
4. Check the departure time at the boarding stop.
5. Determine all required journey segments.
6. Retrieve valid seats from the trip configuration.
7. Retrieve confirmed and unexpired held allocations.
8. Exclude seats with conflicting segments.
9. Return the available seats.

Availability responses represent a current snapshot.

Final availability must be revalidated
during the actual booking transaction.

## 11. Concurrency Control

The system must prevent race conditions.

Unsafe approach:

    Read availability.
    Check availability.
    Save booking without atomic protection.

Two requests may read the same available seat
before either request updates the database.

Selected approach:

- Compound unique index.
- Atomic conditional operations.
- MongoDB transactions.
- Safe expired allocation reclamation.
- Idempotent booking requests.

Critical allocation index:

    { tripId: 1, seatId: 1, segmentIndex: 1 }

Unique: true

Duplicate key errors must be handled
as seat availability conflicts.

## 12. Booking Transaction

The booking transaction should:

1. Validate the authenticated user.
2. Validate trip and journey eligibility.
3. Validate the selected seats.
4. Calculate the authoritative fare.
5. Check existing idempotent requests.
6. Create the pending booking.
7. Acquire all required seat segments.
8. Record the hold expiration.
9. Commit the transaction.

If any required allocation cannot be acquired,
the transaction must be rolled back.

Expired allocations may be reclaimed atomically
only after their expiration is verified.

External payment gateway calls must not occur
inside the database transaction.

MongoDB transactions require a replica set
or an appropriately configured sharded cluster.

## 13. Seat Hold Expiration

Initial demo hold duration:

    5 minutes

Rules:

- Active HELD allocations block overlapping bookings.
- Expired HELD allocations can be safely reclaimed.
- CONFIRMED allocations do not expire.
- A cleanup process removes expired allocations.
- Booking expiration is recorded in booking history.

TTL indexes may support cleanup but do not
guarantee deletion at an exact expiration time.

Application-level expiration checks are mandatory.

## 14. Booking Confirmation

After verified payment:

1. Validate payment amount and currency.
2. Check booking ownership and current state.
3. Validate reservation ownership and expiration.
4. Confirm all required seat allocations.
5. Update the payment record.
6. Update the booking to CONFIRMED.
7. Create ticket records.
8. Commit related database writes atomically.

If payment arrives after reservation expiration,
the system must not confirm an unavailable seat.

Late or duplicate payments require reconciliation
and refund processing where appropriate.

## 15. Indexing Strategy

| Collection | Index | Purpose |
| --- | --- | --- |
| stations | code | Unique station code |
| trains | trainNumber | Unique train number |
| coaches | trainId + coachCode | Unique coach |
| seats | coachId + seatNumber | Unique seat |
| trips | trainId + journeyDate | Trip lookup |
| trips | status + departureAt | Scheduled trips |
| seat_allocations | tripId + seatId + segmentIndex | Prevent duplicates |
| seat_allocations | tripId + segmentIndex | Availability queries |
| seat_allocations | status + expiresAt | Expiration cleanup |
| bookings | bookingNumber | Booking lookup |
| bookings | userId + createdAt | Booking history |
| bookings | userId + idempotencyKey | Safe retries |
| payments | transactionId | Payment lookup |
| tickets | ticketNumber | Ticket verification |
| tickets | bookingId + seatId | Prevent duplicate issuance |

Indexes must be verified using query execution plans.

Additional indexes should be based on
measured query performance.

## 16. Data Validation

Validation occurs at multiple levels:

### Frontend

- Required field checks.
- Input format checks.
- Immediate user feedback.

### Backend

- Authentication and authorization.
- Request schema validation.
- Business rule validation.
- Entity existence checks.
- Fare calculation.
- Journey and seat validation.

### Database

- Schema types.
- Required fields.
- Unique indexes.
- Atomic operations.
- Transactions.

Mongoose validation is not a replacement
for database uniqueness constraints.

## 17. Historical Data Preservation

Historical booking information must not change
when current train information is modified.

Store relevant snapshots of:

- Train name and number.
- Departure and destination names.
- Scheduled journey times.
- Coach and seat information.
- Passenger information required for the ticket.
- Fare and currency.

Snapshots are intentional data duplication
for historical accuracy.

## 18. Security and Privacy

- Use authentication-managed password hashing.
- Protect database connection credentials.
- Validate all incoming data.
- Enforce role and ownership checks.
- Minimize stored personal information.
- Never store raw payment card information.
- Redact sensitive data from logs.
- Use encrypted database connections.
- Apply least-privilege database access.
- Separate development and production databases.

## 19. Backup and Recovery

Planned strategy:

- Regular database backups.
- Restore testing.
- Recovery documentation.
- Restricted backup access.
- Separate environment configurations.

Recovery targets will be defined
during the deployment phase.

## 20. Database Testing

Critical test scenarios:

- Duplicate station codes are rejected.
- Duplicate train numbers are rejected.
- Invalid entity references are rejected.
- Invalid journey sequences are rejected.
- Non-overlapping seat reservations succeed.
- Overlapping seat reservations fail.
- Concurrent seat requests cannot both succeed.
- Failed multi-seat booking rolls back completely.
- Expired reservations can be safely reclaimed.
- Confirmed allocations do not expire.
- Duplicate payment events do not issue extra tickets.
- Unauthorized users cannot access private bookings.
- Historical tickets survive train data changes.

## 21. Known Limitations and Assumptions

- Railway schedules and station data are simulated.
- Example station codes are not official codes.
- Four-seat maximum is a demonstration policy.
- Five-minute seat hold is a demonstration policy.
- One train departure per operating date is assumed.
- Authentication schema details remain adapter-dependent.
- Fare and refund policies require further specification.
- Index performance has not yet been measured.
- Concurrency behavior requires integration testing.

## 22. Document Maintenance

This is an initial database design.

Schemas, indexes and relationships may be refined
during implementation and testing.

Significant changes must be documented,
reviewed and committed to Git.
