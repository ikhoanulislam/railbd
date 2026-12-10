# RailBD - Business Rules Document

## 1. Document Information

- Project: RailBD
- Document Version: 1.0
- Status: Initial Design
- Related Documents:
  - PRD.md
  - architecture.md
  - database-design.md
  - api-design.md

## 2. Purpose

This document defines the business rules that
govern the behavior of the RailBD application.

Business rules must be enforced through backend
services, request validation, database constraints
and automated tests.

All policies are proposed RailBD demonstration
policies, not official Bangladesh Railway policies.

## 3. Global Configuration

| Configuration | Initial Value |
| --- | --- |
| Currency | BDT |
| Application timezone | Asia/Dhaka |
| Stored timestamps | UTC |
| Maximum seats per booking | 4 |
| Minimum seats per booking | 1 |
| Temporary seat hold duration | 5 minutes |
| Default pagination limit | 20 |
| Maximum pagination limit | 100 |
| Payment environment | Sandbox |
| Default user role | PASSENGER |

These values should be centrally configurable
rather than duplicated across modules.

## 4. User and Authentication Rules

### BR-AUTH-01: Registration

Users must provide valid registration information.

### BR-AUTH-02: Unique Identity

Duplicate email accounts must be prevented.

### BR-AUTH-03: Password Security

Passwords must never be stored in plain text.

Authentication credentials must be managed
using the selected authentication framework.

### BR-AUTH-04: Default Role

Public registration must create PASSENGER accounts.

Users cannot assign themselves privileged roles.

### BR-AUTH-05: Authentication Requirement

Users must have a valid authenticated session
before creating a booking.

### BR-AUTH-06: Account Status

Suspended or inactive accounts cannot create bookings
or execute protected operations.

## 5. Authorization Rules

### BR-RBAC-01: Passenger Permissions

Passengers can:

- Search trains.
- Check seat availability.
- Create their own bookings.
- Initiate payments for their own bookings.
- Access their own tickets.
- Cancel eligible bookings.

### BR-RBAC-02: Staff Permissions

Authorized railway staff can:

- Verify passenger tickets.
- View assigned trip passenger lists.
- Manage permitted operational schedules.

### BR-RBAC-03: Administrator Permissions

Authorized administrators can:

- Manage stations.
- Manage trains.
- Manage routes and coaches.
- Manage trips and fares.
- Manage user roles.
- Monitor bookings and payments.

### BR-RBAC-04: Ownership

Passengers must not access another passenger's
private booking, ticket or payment information.

### BR-RBAC-05: Backend Enforcement

Permissions must be enforced on the backend.

Hiding frontend buttons is not sufficient
authorization protection.

## 6. Station and Train Rules

### BR-TRAIN-01: Unique Station Code

Each station must have a unique station code.

### BR-TRAIN-02: Unique Train Number

Each train must have a unique train number.

### BR-TRAIN-03: Valid Entity References

Routes, coaches, seats and trips must reference
valid existing entities.

### BR-TRAIN-04: Historical Records

Stations and trains referenced by historical bookings
must not be deleted in a way that breaks those records.

### BR-TRAIN-05: Inactive Resources

Inactive trains or stations must not be used
to create new incompatible schedules.

## 7. Route Rules

### BR-ROUTE-01: Minimum Stops

A route must contain at least two stations.

### BR-ROUTE-02: Stop Sequence

Route stops must have ordered, unique sequences.

### BR-ROUTE-03: Valid Journey Direction

Departure must precede destination
on the selected trip route.

### BR-ROUTE-04: Different Stations

Departure and destination cannot be identical
for the initial MVP.

### BR-ROUTE-05: Route Versioning

Changes to published routes must preserve
historical trip and booking information.

## 8. Trip and Schedule Rules

### BR-TRIP-01: Trip Identity

A trip represents a specific dated train journey.

Seat inventory belongs to the trip, not the
permanent train document.

### BR-TRIP-02: Schedule Validation

Arrival must occur after departure.

Stop arrival and departure times must be
chronologically consistent.

### BR-TRIP-03: Past Journeys

Passengers cannot create bookings after
the applicable boarding cutoff.

### BR-TRIP-04: Booking Eligibility

Cancelled or completed trips cannot accept
new bookings.

Eligibility must consider the passenger's
boarding station and departure time.

### BR-TRIP-05: Historical Configuration

Published trip schedules, coach configurations
and fare snapshots must preserve existing bookings.

### BR-TRIP-06: Trip Cancellation

Trip cancellation must trigger a controlled workflow
for affected bookings, notifications and refunds.

Confirmed bookings must not be silently deleted.

## 9. Train Search Rules

### BR-SEARCH-01: Required Search Parameters

Required parameters:

- Departure station
- Destination station
- Journey date

### BR-SEARCH-02: Valid Stations

Both selected stations must exist.

### BR-SEARCH-03: Valid Journey

Only trips serving the requested stations
in the correct direction may be returned.

### BR-SEARCH-04: Search Date

Journey date refers to the passenger's boarding
date in the Asia/Dhaka timezone.

### BR-SEARCH-05: Empty Results

When no matching trips exist, return a successful
response containing an empty result collection.

### BR-SEARCH-06: Availability Snapshot

Displayed availability represents a current snapshot.

Final availability must be checked during reservation.

## 10. Seat Selection Rules

### BR-SEAT-01: Minimum Quantity

At least one seat is required per booking.

### BR-SEAT-02: Maximum Quantity

A booking may contain at most four seats.

### BR-SEAT-03: Unique Seat Selection

The same seat cannot appear more than once
within a single booking request.

### BR-SEAT-04: Valid Seat Identity

Every selected seat must belong to the published
configuration of the requested trip.

### BR-SEAT-05: Seat Class

Seat class and fare must be derived from
authoritative trip configuration.

### BR-SEAT-06: Passenger Information

Required passenger information must be provided
for every selected seat.

## 11. Segment-Based Allocation Rules

### BR-ALLOC-01: Independent Trip Inventory

The same physical seat may be booked independently
on different trips.

### BR-ALLOC-02: Segment Identification

A journey occupies all segments from the departure
sequence up to, but excluding, the destination sequence.

Interval convention:

    [startSequence, endSequence)

### BR-ALLOC-03: Non-Overlapping Journeys

Different passengers may reserve the same seat
on non-overlapping segments of the same trip.

Example:

    Khulna -> Jashore -> Dhaka

A passenger may reserve A1 from Khulna to Jashore.

Another passenger may reserve A1 from Jashore
to Dhaka.

### BR-ALLOC-04: Overlap Prevention

Overlapping active allocations for the same seat
and trip are prohibited.

Overlap condition:

    startA < endB AND endA > startB

### BR-ALLOC-05: Allocation Uniqueness

Each occupied segment must have a unique combination:

    tripId + seatId + segmentIndex

A compound unique database index must enforce
this constraint.

### BR-ALLOC-06: Atomic Reservation

All requested seats and their required segments
must be reserved within a successful transaction.

If any required allocation fails, the entire
new reservation must be rolled back.

## 12. Temporary Reservation Rules

### BR-HOLD-01: Hold Creation

An eligible booking request creates a temporary
seat reservation.

### BR-HOLD-02: Hold Duration

The initial hold duration is five minutes.

### BR-HOLD-03: Hold Expiration

The backend must calculate and enforce expiresAt.

Client-side countdowns are informational only.

### BR-HOLD-04: Active Hold Protection

An active hold prevents competing passengers
from reserving overlapping seat segments.

### BR-HOLD-05: Expired Hold Reclamation

Expired allocations must be safely released
or reclaimed through atomic operations.

### BR-HOLD-06: Confirmed Allocation

Confirmed seat allocations must not expire
through temporary hold cleanup.

### BR-HOLD-07: Cleanup

Database TTL mechanisms may support cleanup.

Booking correctness must not depend on
immediate TTL deletion.

### BR-HOLD-08: Repeated Requests

Retrying the same booking request must not
automatically extend its reservation duration.

## 13. Fare and Pricing Rules

### BR-FARE-01: Authoritative Pricing

The backend calculates the final payable fare.

The frontend must not determine the authoritative
booking amount.

### BR-FARE-02: Fare Calculation

For the initial demonstration, the fare will be
derived from the trip's published fare configuration
and the requested journey segments.

    Base fare = Sum of applicable segment fares
    Total fare = Sum of individual passenger fares

Any applicable fees or discounts must be explicitly
defined and included in the price breakdown.

### BR-FARE-03: Monetary Representation

Monetary amounts must be stored as integer
minor units.

Example:

    BDT 850.50 = 85050 paisa

### BR-FARE-04: Price Snapshot

The calculated booking amount must be preserved
when a reservation is created.

### BR-FARE-05: Price Validation

Negative fares and invalid monetary values
must be rejected.

### BR-FARE-06: Currency

Booking and payment currencies must match.

The initial application currency is BDT.

## 14. Booking Lifecycle Rules

### BR-BOOK-01: Initial Status

A successfully created temporary booking starts as:

    PENDING_PAYMENT

### BR-BOOK-02: Confirmation

A booking becomes CONFIRMED only when:

- Payment has been successfully verified.
- Payment amount and currency match.
- Required seat allocations still belong to the booking.
- Reservation is eligible for confirmation.

### BR-BOOK-03: Expiration

An unpaid booking becomes EXPIRED when its
reservation period ends.

### BR-BOOK-04: Failed Booking

FAILED represents an unsuccessful booking that
cannot continue under the configured policy.

A single failed payment attempt does not
necessarily make the entire booking FAILED.

### BR-BOOK-05: Cancellation

A booking becomes CANCELLED only through
an authorized cancellation workflow.

### BR-BOOK-06: Allowed Transitions

| Current State | Allowed Next States |
| --- | --- |
| PENDING_PAYMENT | CONFIRMED, EXPIRED, FAILED, CANCELLED |
| CONFIRMED | CANCELLED |
| EXPIRED | None |
| FAILED | None |
| CANCELLED | None |

Payment reconciliation is tracked separately.

An expired or cancelled booking must not be
silently restored by a late payment notification.

### BR-BOOK-07: Booking Number

Every booking must have a unique booking number.

### BR-BOOK-08: Booking History

Historical booking records must be preserved
according to the applicable retention policy.

## 15. Payment Rules

### BR-PAY-01: Supported Gateways

Initial payment integrations:

- SSLCOMMERZ sandbox
- Stripe test mode

### BR-PAY-02: Booking Ownership

Only an authorized booking owner may initiate
the normal passenger payment workflow.

### BR-PAY-03: Payment Eligibility

Payment initiation requires an eligible booking
with a valid reservation.

### BR-PAY-04: Transaction Identity

Each payment attempt must have a unique
internal transaction identifier.

### BR-PAY-05: Payment Verification

Payment must be verified using the payment
gateway's supported server-side mechanism.

Frontend redirects and success messages are
not sufficient proof of payment.

### BR-PAY-06: Payment Matching

Verified payment details must match:

- Expected transaction identity.
- Associated booking.
- Expected amount.
- Expected currency.

### BR-PAY-07: Failed Payment

Failed payments must not confirm bookings.

Additional payment attempts may be allowed
while the booking remains eligible.

### BR-PAY-08: Duplicate Notifications

Repeated gateway notifications must not create
duplicate confirmations or tickets.

### BR-PAY-09: Late Payments

Payments received after reservation expiration
must enter reconciliation.

Unavailable seats must never be confirmed.

### BR-PAY-10: Multiple Successful Payments

Additional successful payments for an already
settled booking must be reconciled and refunded
where appropriate.

### BR-PAY-11: Sensitive Payment Data

Raw payment card details must never be stored.

## 16. Idempotency Rules

### BR-IDEM-01: Booking Requests

Booking creation requires an idempotency key.

### BR-IDEM-02: Same Key and Same Input

Return the original operation result without
creating another booking.

### BR-IDEM-03: Same Key and Different Input

Reject the request with an idempotency conflict.

### BR-IDEM-04: Payment Operations

Payment initialization, payment notifications
and refunds must support safe repeated processing.

### BR-IDEM-05: Concurrent Retries

Concurrent requests using the same idempotency
key must be handled safely.

## 17. Ticket Rules

### BR-TICKET-01: Ticket Eligibility

Tickets may be issued only for confirmed bookings.

### BR-TICKET-02: Ticket Quantity

Issue one ticket per booked passenger seat.

### BR-TICKET-03: Unique Ticket Number

Every ticket must have a unique ticket number.

### BR-TICKET-04: Ticket Contents

A ticket should contain:

- Ticket number
- Booking number
- Passenger name
- Train name and number
- Departure and destination
- Journey date and scheduled time
- Coach and seat information
- Seat class
- Fare and currency
- Verification information

### BR-TICKET-05: Duplicate Prevention

Repeated payment notifications must not issue
additional tickets for the same booked seat.

### BR-TICKET-06: Ticket Ownership

Only authorized users may view or download
private ticket information.

### BR-TICKET-07: Demonstration Notice

Generated tickets must clearly state that they
are demonstration tickets and are not valid
for actual Bangladesh Railway travel.

### BR-TICKET-08: Ticket Verification

Ticket verification must check the current
server-side ticket and booking status.

Cancelled tickets must not be accepted.

## 18. Cancellation Rules

### BR-CANCEL-01: Authorization

Cancellation requires booking ownership
or appropriate administrative permission.

### BR-CANCEL-02: Cancellation Eligibility

The backend must evaluate the configured
cancellation policy.

### BR-CANCEL-03: Booking Status

Only eligible pending or confirmed bookings
may be cancelled.

### BR-CANCEL-04: Seat Release

Successful cancellation must release the
appropriate seat allocations safely.

### BR-CANCEL-05: Ticket Invalidation

Tickets associated with a cancelled booking
must become invalid for travel.

### BR-CANCEL-06: Audit Trail

Cancellation information must include
appropriate timestamps, actor and reason.

### BR-CANCEL-07: Partial Cancellation

The initial implementation will support
whole-booking cancellation.

Individual passenger cancellation is deferred
until its business rules are specified.

## 19. Refund Rules

### BR-REFUND-01: Eligibility

Refunds require an eligible verified payment.

### BR-REFUND-02: Maximum Refund

Total successful refunds must not exceed
the refundable paid amount.

### BR-REFUND-03: Authoritative Calculation

Refund amounts must be calculated by the backend.

### BR-REFUND-04: Refund Lifecycle

Refund status must be tracked separately
from booking status.

Allowed statuses:

- PENDING
- PROCESSING
- SUCCEEDED
- FAILED

### BR-REFUND-05: Verification

A refund is successful only after appropriate
gateway confirmation.

### BR-REFUND-06: Duplicate Prevention

Repeated refund requests must not create
unintended duplicate refunds.

### BR-REFUND-07: Refund Policy

Specific cancellation fees, refund percentages
and cutoff periods are not finalized.

Automated confirmed-booking refunds must not
be enabled until these policies are defined.

## 20. AI Assistant Rules

### BR-AI-01: Grounded Information

The assistant must use application data
when providing train information.

### BR-AI-02: No Fabricated Availability

The assistant must not invent schedules,
seat availability or ticket prices.

### BR-AI-03: Privacy

The assistant must not disclose unauthorized
passenger or booking information.

### BR-AI-04: Authorization

AI-generated actions must follow the same
authentication and authorization rules
as normal application requests.

### BR-AI-05: Booking Confirmation

An AI response alone cannot confirm
a booking or payment.

## 21. Notification Rules

### BR-NOTIFY-01: Booking Confirmation

A confirmation notification should be sent
after a booking is successfully confirmed.

### BR-NOTIFY-02: Cancellation

Affected passengers should receive appropriate
cancellation notifications.

### BR-NOTIFY-03: Notification Failure

Notification delivery failure must not
automatically reverse a confirmed booking.

### BR-NOTIFY-04: Retry Handling

Notification retries should avoid
unnecessary duplicate messages.

## 22. Data Integrity Rules

- All entity identifiers must be validated.
- Related database writes must remain consistent.
- Critical uniqueness rules must be enforced.
- Historical booking information must be preserved.
- Sensitive information must be protected.
- Invalid state transitions must be rejected.
- Administrative changes must be auditable.

## 23. Business Rule Test Cases

| Test ID | Scenario | Expected Result |
| --- | --- | --- |
| TC-01 | Guest creates booking | Rejected |
| TC-02 | Passenger creates valid booking | Accepted |
| TC-03 | Same departure and destination | Rejected |
| TC-04 | Invalid station sequence | Rejected |
| TC-05 | Past boarding time | Rejected |
| TC-06 | Select zero seats | Rejected |
| TC-07 | Select five seats | Rejected |
| TC-08 | Select duplicate seat IDs | Rejected |
| TC-09 | Select occupied seat | Rejected |
| TC-10 | Non-overlapping seat segments | Accepted |
| TC-11 | Overlapping seat segments | Rejected |
| TC-12 | Concurrent conflicting bookings | Only one succeeds |
| TC-13 | Partial allocation failure | Transaction rolled back |
| TC-14 | Expired temporary hold | Safely reclaimable |
| TC-15 | Confirmed seat hold cleanup | Seat remains allocated |
| TC-16 | Manipulated client fare | Authoritative fare used |
| TC-17 | Payment amount mismatch | Not confirmed |
| TC-18 | Verified eligible payment | Booking confirmed |
| TC-19 | Duplicate payment notification | No duplicate ticket |
| TC-20 | Late payment | Reconciliation |
| TC-21 | Repeated booking key and input | Original result returned |
| TC-22 | Same key with different input | Conflict |
| TC-23 | Access another user's booking | Rejected |
| TC-24 | Passenger creates admin resource | Rejected |
| TC-25 | Cancelled ticket verification | Invalid ticket |
| TC-26 | Excessive refund amount | Rejected |
| TC-27 | Notification delivery failure | Booking remains confirmed |
| TC-28 | AI invents unavailable train | Response must be corrected |

## 24. Requirement Traceability

| Business Rule | Related Requirement |
| --- | --- |
| BR-AUTH-05 | FR-02 |
| BR-RBAC-05 | FR-04 |
| BR-SEARCH-01 | FR-09 |
| BR-ALLOC-04 | FR-13 |
| BR-ALLOC-06 | FR-12, FR-13 |
| BR-HOLD-03 | FR-12 |
| BR-BOOK-02 | FR-14, FR-16 |
| BR-PAY-05 | FR-16 |
| BR-TICKET-01 | FR-17 |
| BR-CANCEL-02 | FR-19 |
| BR-REFUND-03 | FR-20 |
| BR-AI-01 | FR-24 |

## 25. Implementation Principles

Business rules should be implemented using:

- Centralized domain constants.
- Request validation schemas.
- Service-layer business logic.
- Authorization middleware.
- Database constraints.
- Atomic operations and transactions.
- Automated unit and integration tests.

Rules should not be unnecessarily duplicated
across unrelated application modules.

## 26. Known Assumptions and Pending Decisions

- Initial railway data is simulated.
- Four-seat maximum is a demo policy.
- Five-minute hold duration is a demo policy.
- Fare calculation is initially simplified.
- Cancellation cutoff is not finalized.
- Refund percentages are not finalized.
- Payment processing is sandbox-only.
- No official railway inventory integration exists.
- Production policies require further validation.

## 27. Document Maintenance

This document is a living business specification.

Significant rule changes must be reflected in:

- Product requirements.
- Database design.
- API contracts.
- Application implementation.
- Automated test cases.
- User-facing documentation.

All changes must be reviewed and committed to Git.
