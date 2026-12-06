# Eventora system flow

```mermaid
flowchart TD
    Visitor[Visitor / Attendee] --> UI[React + Vite client]
    Admin[Administrator] --> UI

    UI -->|Browse, search, filter| EventAPI[GET /api/events]
    EventAPI --> Events[(MongoDB: Events)]
    Events --> EventAPI
    EventAPI --> UI

    Visitor -->|Register| Register[POST /api/auth/register]
    Register -->|Hash password| Users[(MongoDB: Users)]
    Register -->|Create account-verification OTP| OTPs[(MongoDB: OTPs - 5 min TTL)]
    Register -->|Send OTP| Email[Gmail SMTP via Nodemailer]
    Email -->|OTP email| Visitor

    Visitor -->|Submit account OTP| Verify[POST /api/auth/verify-otp]
    Verify --> OTPs
    Verify -->|Mark user verified| Users
    Verify -->|Return JWT + user| UI
    UI -->|Persist JWT and user| Storage[Browser localStorage]

    Visitor -->|Log in| Login[POST /api/auth/login]
    Login --> Users
    Login -->|Verified account| Token[JWT]
    Login -->|Unverified account: send new OTP| Email
    Token --> Storage

    Storage -->|Bearer token| Guard[Express protect middleware]
    Guard -->|Invalid or missing token| Denied[401 Unauthorized]
    Guard -->|Authenticated user| BookingOTP[POST /api/bookings/send-otp]
    BookingOTP -->|Replace and store booking OTP| OTPs
    BookingOTP --> Email
    Email -->|Booking OTP email| Visitor

    Visitor -->|Event ID + booking OTP| CreateBooking[POST /api/bookings]
    CreateBooking --> OTPs
    CreateBooking -->|Validate event, availability, no active duplicate| Events
    CreateBooking -->|Create pending booking| Bookings[(MongoDB: Bookings)]
    CreateBooking -->|Consume OTP| OTPs
    Bookings --> UserDashboard[User dashboard: view or cancel]

    Admin -->|Bearer token| Guard
    Guard --> RoleCheck{admin middleware}
    RoleCheck -->|Denied| Forbidden[403 Admin only]
    RoleCheck -->|Allowed| AdminDashboard[Admin dashboard]
    AdminDashboard -->|Create, update, delete event| EventWrite[POST / PUT / DELETE /api/events]
    EventWrite --> Events
    AdminDashboard -->|Review all bookings| BookingList[GET /api/bookings/my]
    BookingList --> Bookings
    BookingList --> AdminDashboard

    AdminDashboard -->|Set paid or not_paid and confirm| Confirm[PUT /api/bookings/:id/confirm]
    Confirm -->|Update status to confirmed| Bookings
    Confirm -->|Decrease available seats| Events
    Confirm -->|Confirmation email| Email
    Email -->|Confirmed-booking email| Visitor

    UserDashboard -->|Cancel own booking| Cancel[DELETE /api/bookings/:id]
    AdminDashboard -->|Cancel any booking| Cancel
    Cancel -->|Set status cancelled| Bookings
    Cancel -->|Restore one seat if previously confirmed| Events
```

## Key rules

- The client adds the JWT from local storage to API requests as a bearer token.
- Account and booking OTP records expire automatically after five minutes.
- A booking begins as `pending`; only an administrator can mark it `confirmed`.
- Seat inventory changes only when a booking is confirmed or when a confirmed booking is cancelled.
