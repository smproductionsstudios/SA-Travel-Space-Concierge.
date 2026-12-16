MASTER DEVELOPMENT PROMPT

SA TRAVEL SPACE CONCIERGE – FULLY FUNCTIONAL BOOKING & PAYMENT PLATFORM

Project: SA Travel Space Concierge
Brand owner: SM PRODUCTIONS STUDIOS
Market: South Africa and international travellers
Currency: South African Rand (ZAR)
Objective: Build a fully operational, secure, mobile-friendly travel booking and payment application.

1. IMPORTANT DEVELOPMENT INSTRUCTIONS

Build a real, production-ready application, not a demonstration, prototype or static website.

First inspect the existing GitHub repository, its framework, files, database configuration and existing features.

Preserve working features and existing branding. Do not unnecessarily replace the project or destroy existing data.

Complete the application from frontend to backend, including database, authentication, payment integration, booking management and administration.

Do not use fake buttons, simulated payments, dummy booking confirmations or non-functional forms.

If an external service requires credentials, create the integration and clearly identify the required environment variables. Never pretend an integration is operational without valid credentials.

2. CUSTOMER REGISTRATION AND LOGIN

Customers must be able to:

- Register using their full name, email address and phone number.
- Create a secure password.
- Log in and log out.
- Reset forgotten passwords.
- Verify their email address.
- Access their personal dashboard.
- Update their personal information.
- View their booking history.
- View payment history.
- Download booking confirmations and receipts.

Each customer must only access their own private information.

3. TRAVEL BOOKING SYSTEM

Create functional booking services for:

1. Domestic flights.
2. International flights.
3. Hotels.
4. Guesthouses and B&Bs.
5. Car rentals.
6. Conference venues.
7. Meeting spaces.
8. Holiday accommodation.

Each booking form must collect relevant information, including:

- Travel destination.
- Departure location where applicable.
- Check-in and check-out dates.
- Departure and return dates for flights.
- Number of adults and children.
- Room requirements.
- Vehicle requirements.
- Customer contact details.
- Special requests.

Customers must be able to select a service, submit a booking and receive a unique booking reference.

IMPORTANT: Do not advertise live flight, hotel or vehicle availability unless a real supplier/API integration verifies it. Where supplier confirmation is required, bookings must show PENDING CONFIRMATION until an administrator confirms availability.

4. PAYMENT SYSTEM – CRITICAL

Integrate a real South African payment gateway.

Support a gateway adapter that can integrate with PayFast or Yoco, subject to merchant account approval and API credentials.

Customers must have these payment options:

OPTION A: FULL PAYMENT

- Pay the entire booking amount.
- Receive payment confirmation.
- Receive a transaction reference.
- Update booking payment status automatically.

OPTION B: DEPOSIT PAYMENT

- Pay a configurable deposit towards a booking.
- Show the remaining balance.
- Display the payment deadline.
- Allow customers to settle the outstanding amount.

OPTION C: RESERVE NOW, PAY LATER

- Submit a booking reservation without immediate full payment.
- Generate a reservation reference.
- Display the reservation expiry date and payment deadline.
- Allow customers to complete payment later.
- Automatically expire unpaid reservations according to configured rules.

The administrator must be able to configure deposits, deadlines and reservation policies.

Never mark a booking as paid simply because a customer returns to a success page.

Verify payment through authenticated server-side gateway webhooks.

Prevent duplicate transactions, fraudulent payment notifications and double booking.

Never store customers' raw card details.

5. PAYMENT AND BOOKING STATUS

Create the following statuses:

BOOKING:

- Pending.
- Awaiting payment.
- Awaiting supplier confirmation.
- Confirmed.
- Cancelled.
- Expired.
- Completed.

PAYMENT:

- Unpaid.
- Deposit paid.
- Partially paid.
- Fully paid.
- Failed.
- Refund pending.
- Refunded.

Keep booking and payment statuses separate.

6. CUSTOMER DASHBOARD

Create a professional dashboard where customers can:

- View upcoming trips.
- View pending reservations.
- Complete outstanding payments.
- View confirmed bookings.
- Download invoices and receipts.
- Cancel eligible reservations according to policy.
- Contact customer support.
- Track booking progress.

7. ADMINISTRATION DASHBOARD

Create a secure administrator-only dashboard.

Administrators must be able to:

- View all registered customers.
- View all bookings.
- Search booking references.
- Confirm or reject reservations.
- Manage accommodation listings.
- Manage travel services.
- Update prices and service fees.
- Configure deposit percentages.
- Set reservation expiry periods.
- Track all transactions.
- Process authorised refunds through the payment gateway.
- View outstanding balances.
- Manage customer enquiries.
- View business revenue reports.
- Export booking and payment reports.

Use role-based access control. Customers must never access administrator functions.

8. AUTOMATED NOTIFICATIONS

Implement email notifications for:

- Successful registration.
- Booking submission.
- Reservation confirmation.
- Payment received.
- Deposit received.
- Outstanding payment reminders.
- Booking cancellation.
- Refund processing.

Include WhatsApp contact integration for customer support.

Do not claim an email or WhatsApp notification was delivered unless the provider confirms delivery.

9. DATABASE AND BACKEND

Implement a real persistent database.

Create appropriate tables or collections for:

- Users.
- Customer profiles.
- Administrator accounts.
- Bookings.
- Travel services.
- Accommodation.
- Payments.
- Payment transactions.
- Reservations.
- Refunds.
- Notifications.
- Customer enquiries.
- Audit logs.

Use secure authentication and database access policies.

Ensure data remains available after users log out or the application is redeployed.

Do not use local browser storage as the primary database.

10. DESIGN AND BRANDING

Use the existing SA Travel Space Concierge identity.

Design a premium, modern travel experience with:

- Professional travel photography.
- Elegant navigation.
- Clear booking buttons.
- Easy-to-read pricing.
- Mobile-first responsive layouts.
- Professional customer dashboards.
- Secure payment checkout.
- Consistent branding.

The application must work on Android phones, iPhones, tablets and desktop computers.

11. SECURITY REQUIREMENTS

Implement:

- Secure password hashing.
- Server-side authentication.
- Role-based authorisation.
- Input validation.
- Protection against SQL injection.
- Protection against cross-site scripting.
- Secure payment webhook verification.
- Rate limiting.
- Secure environment variables.
- Audit logging.
- Appropriate customer data protection.
- POPIA-conscious privacy and data handling.

Never expose secret API keys in frontend code or GitHub.

12. TESTING REQUIREMENTS

Before declaring the application complete, test:

1. Customer registration.
2. Customer login.
3. Password recovery.
4. Booking submission.
5. Booking reference generation.
6. Full payment.
7. Deposit payment.
8. Reserve-now-pay-later.
9. Outstanding balance calculations.
10. Payment gateway webhook verification.
11. Duplicate payment prevention.
12. Booking confirmation.
13. Booking cancellation.
14. Refund processing.
15. Administrator login.
16. Administrator booking management.
17. Customer privacy and permissions.
18. Mobile responsiveness.
19. Database persistence.
20. Email notifications.

Use automated tests and real payment gateway sandbox transactions.

Fix all critical errors before deployment.

13. DEPLOYMENT

Prepare the application for production deployment.

Provide:

- Database setup instructions.
- Environment variable checklist.
- Payment gateway setup instructions.
- Email provider configuration.
- Production deployment instructions.
- Database migration instructions.
- Administrator account setup.
- Backup and recovery instructions.

Never expose administrator credentials or payment secrets.

14. FINAL ACCEPTANCE REQUIREMENTS

Do not declare the project complete merely because the website loads.

The application is complete only when:

- Customers can register and log in.
- Customers can create real bookings.
- Customers can make full payments.
- Customers can make deposit payments.
- Customers can reserve and pay later.
- Real payment gateway confirmations update the database.
- Customers can track their bookings.
- Administrators can manage the entire operation.
- All essential features pass testing.
- The application works on mobile and desktop.
- Production integrations have been configured and verified.

If an external integration is awaiting credentials or approval, clearly identify it as pending rather than claiming it works.

FINAL INSTRUCTION: Build this as a real commercial travel booking business application owned by SM PRODUCTIONS STUDIOS. Prioritise functionality, security, reliability and ease of use over decorative design. Inspect the repository first, implement the application in manageable stages, run the tests, fix errors and provide a final report identifying what is working and what still requires external configuration.