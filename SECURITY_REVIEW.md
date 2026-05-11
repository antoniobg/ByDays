# Security Review — antoniobg/ByDays

**Date:** 2026-05-11  
**Scan type:** At-rest cron (automated)  
**Stack:** Rails 4.0.8 (EOL), PostgreSQL, server-rendered HTML  
**Domain:** Hotel booking platform (hotels → room types → rooms → bookings)

## Summary

**5 validated findings:** 2 Critical, 3 High

---

## Finding 1 — CRITICAL: Hardcoded `secret_key_base` Enables Session Forgery / RCE

**Location:** `config/initializers/secret_token.rb:12`

**Description:** The Rails `secret_key_base` is hardcoded directly in source code and committed to a public GitHub repository. This key is used to sign and encrypt session cookies. In Rails 4.0.8, the default session serializer is `Marshal`, and the CookieStore uses `secret_key_base` for both signing (HMAC) and encryption (AES-CBC). An attacker with this key can craft arbitrary encrypted+signed session cookies containing malicious serialized Ruby objects.

**Impact:** Remote Code Execution (RCE) on the server. An attacker can craft a session cookie containing a `Marshal`-serialized payload that executes arbitrary Ruby code when Rails deserializes the session. This is a well-documented Rails 4 CookieStore attack when the secret key is known.

**Attack Path:**
1. Clone the public repo or view `config/initializers/secret_token.rb` on GitHub
2. Extract `secret_key_base = '3d2b6898e166c4a6...'`
3. Use a tool like `rails-session-cookie-cracker` to generate a valid encrypted session cookie containing a malicious `Marshal` payload (e.g., an `ERB` template executing system commands)
4. Send an HTTP request with the crafted `_ByDays_session` cookie
5. Rails deserializes the cookie → arbitrary code executes on the server

**Evidence:**
- `config/initializers/secret_token.rb:12`
- `config/initializers/session_store.rb` (CookieStore)
- Rails 4.0.8 uses Marshal serializer by default

**Remediation:**
- Immediately rotate the `secret_key_base`
- Move the secret to an environment variable: `ENV['SECRET_KEY_BASE']`
- Upgrade to a supported Rails version that uses JSON session serializer by default
- Consider switching to `config.action_dispatch.cookies_serializer = :json`

---

## Finding 2 — CRITICAL: No Authentication or Authorization — All Admin Operations Public

**Location:** All controllers (`app/controllers/hotels_controller.rb`, `app/controllers/room_types_controller.rb`, `app/controllers/bookings_controller.rb`)

**Description:** The application has zero authentication. There is no user model, no login system, no session-based auth, and no authorization middleware. The "admin" functionality is gated only by `params[:admin]` checks in view templates, which merely show/hide UI elements (links to edit, delete, create). All controller actions — including `create`, `update`, and `destroy` — are accessible to any anonymous HTTP client.

**Impact:** Complete data integrity compromise. Any anonymous attacker can create, modify, or delete all hotels, room types, and bookings in the system.

**Attack Path:**
1. An attacker sends `DELETE /hotels/1` → deletes a hotel and all its room types/rooms/bookings (cascading `dependent: :destroy`)
2. `POST /hotels` with `hotel[name]=Fake&hotel[address]=...` → creates a fraudulent hotel listing
3. `PUT /hotels/1` with modified params → changes any hotel's details, including injecting malicious picture URLs
4. `DELETE /bookings/1` → cancels any customer's booking
5. No authentication or CSRF beyond the standard Rails token (which is obtainable from any GET request)

**Evidence:**
- No `before_action` authentication filter in any controller
- `params[:admin]` used only in views (e.g., `app/views/hotels/index.html.erb:3`, `app/views/hotels/show.html.erb:3`)
- No Devise, Warden, or any auth gem in `Gemfile`

**Remediation:**
- Implement a proper authentication system (e.g., Devise)
- Add authorization checks (e.g., `before_action :authenticate_admin!` on all mutating actions)
- Remove the `params[:admin]` pattern entirely

---

## Finding 3 — HIGH: Booking Price Tampering via Permitted `total_price` Parameter

**Location:** `app/controllers/bookings_controller.rb:43-44`

**Description:** The `booking_params` strong parameters method permits `:total_price` from user input. While the booking form renders `total_price` as a `readonly` number field, the `readonly` attribute is a client-side HTML attribute that provides no server-side protection. An attacker can intercept the POST request and set `total_price` to any value (including 0, negative, or an arbitrary amount). The controller creates the booking with `Booking.new(booking_params)`, directly accepting the attacker-supplied price.

**Impact:** Financial fraud — guests can book hotel rooms at zero cost or any arbitrary price. This directly impacts revenue.

**Attack Path:**
1. Navigate to a hotel → check room availability for desired dates
2. On the booking form page (`GET /rooms/:room_id/bookings/new`), note the calculated `total_price`
3. When submitting the booking form (`POST /rooms/:room_id/bookings`), intercept the request with a proxy (Burp Suite, browser DevTools)
4. Change `booking[total_price]` from e.g. `500` to `0`
5. Submit the modified request → booking is created with `total_price = 0`
6. There is no server-side price recalculation in the `create` action

**Evidence:**
- `app/controllers/bookings_controller.rb:44` — `params.require(:booking).permit(..., :total_price, ...)`
- `app/controllers/bookings_controller.rb:21` — `@booking = Booking.new(booking_params)` (no price recalculation)
- `app/views/bookings/new.html.erb:21` — `readonly: true` (client-side only)

**Remediation:**
- Remove `:total_price` from `booking_params`
- Recalculate `total_price` server-side in the `create` action:
  ```ruby
  @booking.total_price = @room.room_type.price * (@booking.end_date - @booking.start_date).to_i
  ```

---

## Finding 4 — HIGH: Unauthenticated PII Exposure via Booking Enumeration

**Location:** `app/controllers/bookings_controller.rb:5-7`, `app/views/bookings/show.html.erb`

**Description:** The bookings index endpoint (`GET /bookings?customer_email=...`) returns all bookings for any email address with no authentication. An attacker can query arbitrary emails and see booking details. Additionally, the show endpoint (`GET /bookings/:id`) exposes customer name, email, hotel, room type, and total price — and booking IDs are sequential integers, making enumeration trivial.

**Impact:** PII exposure (customer names and emails), booking details leakage (travel patterns, dates, hotels, prices). Enables targeted social engineering, competitive intelligence, or stalking.

**Attack Path:**
1. Send `GET /bookings?customer_email=victim@example.com` → see all bookings for that email (hotel names, dates, prices)
2. Enumerate booking IDs: `GET /bookings/1`, `GET /bookings/2`, ..., `GET /bookings/N` → each returns customer_name, customer_email, hotel, room type, total_price
3. No authentication required for either endpoint
4. The sequential integer IDs make exhaustive enumeration trivial

**Evidence:**
- `app/controllers/bookings_controller.rb:6` — `@bookings = Booking.where(customer_email: params[:customer_email])`
- `app/controllers/bookings_controller.rb:52` — `@booking = Booking.find(params[:id])` (no ownership check)
- `app/views/bookings/show.html.erb:4-5` — renders `customer_name` and `customer_email`

**Remediation:**
- Require authentication to view bookings
- Scope bookings to the authenticated user: `current_user.bookings`
- Use UUIDs instead of sequential IDs for booking lookup
- At minimum, implement a secret token per booking for unauthenticated access

---

## Finding 5 — HIGH: Unauthenticated Booking Cancellation (IDOR)

**Location:** `app/controllers/bookings_controller.rb:36-40`, `config/routes.rb:19`

**Description:** The `DELETE /bookings/:id` endpoint destroys any booking by ID without verifying ownership or requiring authentication. Combined with sequential integer IDs, an attacker can cancel any customer's hotel booking. While Rails CSRF protection is enabled, the CSRF token is freely obtainable from any GET request to the application (since no pages require auth), so it provides no meaningful barrier to a direct attacker.

**Impact:** Denial of service to legitimate customers — their hotel bookings are cancelled without notification or consent. Could cause significant disruption if bookings are cancelled before a customer's trip.

**Attack Path:**
1. Send `GET /` to obtain a valid CSRF `authenticity_token` from any page's HTML
2. Enumerate booking IDs (sequential integers): send `DELETE /bookings/1` with the CSRF token
3. `BookingsController#destroy` calls `@booking = Booking.find(params[:id])` → `@booking.destroy`
4. No ownership verification — the booking is permanently deleted
5. Repeat for any/all booking IDs

**Evidence:**
- `app/controllers/bookings_controller.rb:51-52` — `Booking.find(params[:id])` with no scope
- `app/controllers/bookings_controller.rb:37` — `@booking.destroy` with no ownership check
- `config/routes.rb:19` — `DELETE /bookings/:id` route

**Remediation:**
- Require authentication before allowing booking cancellation
- Verify the authenticated user owns the booking before destroying it
- Use non-guessable identifiers (UUIDs) for bookings
- Add a cancellation confirmation token sent via email
