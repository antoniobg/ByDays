# Security Review — antoniobg/ByDays

**Scan type:** Scheduled at-rest codebase review
**Date:** 2026-05-06
**Branch:** `master`
**Framework:** Ruby on Rails 4.0.8 / PostgreSQL

---

## Summary

This hotel booking application has **5 validated security findings** (1 Critical, 3 High, 1 Medium). The most severe issue is a hardcoded `secret_key_base` committed to a public repository, which enables Remote Code Execution via deserialization attacks against Rails 4.0's default Marshal-based cookie store.

The application has **no authentication or authorization system whatsoever** — what appears to be an "admin" mode is purely a client-side UI toggle (`?admin=true` query parameter) with zero server-side enforcement.

---

## Findings

```json
{
  "findings": [
    {
      "severity": "critical",
      "location": "config/initializers/secret_token.rb:12",
      "description": "The Rails `secret_key_base` is hardcoded in source code and committed to a public GitHub repository. In Rails 4.0, the default cookie serializer uses `Marshal`. An attacker who knows this key can craft a signed session cookie containing a malicious serialized Ruby object, achieving **Remote Code Execution** on the server.",
      "impact": "Full server compromise. An attacker can execute arbitrary code on the server, read/write the database, access environment variables and secrets, pivot to internal infrastructure, and exfiltrate all data.",
      "verified": true,
      "attack_path": "1. Attacker reads the public repository and obtains the `secret_key_base` value (`3d2b6898e166...`).\n2. Rails 4.0.8 uses `Marshal` as the default cookie serializer (`cookie_store` session with no custom serializer configured).\n3. Attacker crafts a cookie with a malicious `Marshal` payload (e.g., using `ERB` or `Gem::Requirement` gadget chains) and signs it with the known key.\n4. Attacker sends the crafted `_ByDays_session` cookie to any endpoint.\n5. Rails deserializes the cookie → malicious payload executes → full RCE.",
      "evidence": [
        "config/initializers/secret_token.rb:12",
        "config/initializers/session_store.rb:3",
        "Gemfile:4 (rails 4.0.8 — Marshal is default serializer)"
      ],
      "remediation": "1. **Immediately rotate** the `secret_key_base` to a new random value.\n2. Store the secret in an environment variable (`ENV['SECRET_KEY_BASE']`), never in source code.\n3. Upgrade Rails to a supported version (>= 7.x) which defaults to JSON cookie serialization.\n4. Consider revoking all existing sessions after rotation.\n\n```ruby\n# config/initializers/secret_token.rb\nByDays::Application.config.secret_key_base = ENV.fetch('SECRET_KEY_BASE')\n```",
      "poc_video_notes": "PoC video not generated — exploit involves crafting a malicious Marshal payload which would require a running target server. The attack is well-documented (CVE-2013-0156 family, Rails cookie deserialization RCE)."
    },
    {
      "severity": "high",
      "location": "app/controllers/hotels_controller.rb:1-51, app/controllers/room_types_controller.rb:1-71",
      "description": "The application has **no authentication or authorization**. The 'admin' mode is implemented as a `params[:admin]` check in ERB views that only toggles visibility of edit/delete UI links. Controllers perform no server-side authorization — any anonymous user can create, update, or delete hotels and room types by sending direct HTTP requests.",
      "impact": "Any anonymous visitor can destroy all hotels, modify hotel data (name, description, images), create/delete room types, and fully control the application's content. This is a complete authorization bypass.",
      "verified": true,
      "attack_path": "1. Attacker visits any page and obtains the CSRF token from the `<meta>` tag.\n2. Attacker sends `DELETE /hotels/1` with the CSRF token → hotel is deleted.\n3. Attacker sends `POST /hotels` with arbitrary data → creates a hotel.\n4. Attacker sends `PUT /hotels/1` → modifies any hotel.\n5. Same applies to room types via `/hotels/:id/room_types/` routes.\n6. No login, session, or role check exists anywhere in the controller chain.",
      "evidence": [
        "app/controllers/hotels_controller.rb:37-41 (destroy — no auth check)",
        "app/controllers/hotels_controller.rb:28-34 (update — no auth check)",
        "app/controllers/room_types_controller.rb:39-42 (destroy — no auth check)",
        "app/views/hotels/index.html.erb:2-5 (view-only admin gating)",
        "app/controllers/application_controller.rb:1-5 (no auth before_action)"
      ],
      "remediation": "Implement a proper authentication system (e.g., Devise) and add authorization checks (e.g., `before_action :authenticate_admin!`) to all mutating controller actions. At minimum:\n\n```ruby\nclass ApplicationController < ActionController::Base\n  protect_from_forgery with: :exception\n\n  def authenticate_admin!\n    unless current_user&.admin?\n      redirect_to root_path, alert: 'Not authorized'\n    end\n  end\nend\n\nclass HotelsController < ApplicationController\n  before_action :authenticate_admin!, except: [:index, :show]\n  # ...\nend\n```"
    },
    {
      "severity": "high",
      "location": "app/controllers/bookings_controller.rb:43-44",
      "description": "The `booking_params` strong parameters whitelist includes `:total_price` and `:room_id`. While the booking form marks `total_price` as `readonly` in HTML, this is a client-side-only control. An attacker can modify the POST body to set any `total_price` value (e.g., 0) and also change the `room_id` to book a different room than intended.",
      "impact": "Financial fraud — an attacker can book any room at any price (including $0). The `room_id` parameter also allows booking rooms that weren't checked for availability, bypassing the availability flow entirely.",
      "verified": true,
      "attack_path": "1. Attacker starts the normal booking flow: checks availability, gets redirected to `/rooms/:room_id/bookings/new`.\n2. The form pre-fills `total_price` (calculated server-side) and dates as readonly fields.\n3. Attacker intercepts the `POST /rooms/:room_id/bookings` request.\n4. Attacker changes `booking[total_price]` to `0` and optionally changes `booking[room_id]` to any room ID.\n5. Controller creates booking with `Booking.new(booking_params)` using attacker-controlled values.\n6. `@booking.room = @room` sets room from URL param, but `booking_params` also includes `:room_id` which is mass-assigned in `Booking.new(booking_params)` — the URL-based assignment on line 22 overwrites it, but `total_price` remains attacker-controlled.",
      "evidence": [
        "app/controllers/bookings_controller.rb:44 (permits :total_price, :room_id)",
        "app/controllers/bookings_controller.rb:20-24 (create action uses booking_params)",
        "app/views/bookings/new.html.erb:20-21 (readonly is HTML-only)"
      ],
      "remediation": "Remove `:total_price` and `:room_id` from permitted parameters. Calculate the price server-side in the `create` action:\n\n```ruby\ndef booking_params\n  params.require(:booking).permit(:start_date, :end_date, :customer_email, :customer_name)\nend\n\ndef create\n  @booking = Booking.new(booking_params)\n  @booking.room = @room\n  @booking.total_price = @room.room_type.price * (@booking.end_date - @booking.start_date).to_i\n  # ...\nend\n```"
    },
    {
      "severity": "high",
      "location": "app/controllers/bookings_controller.rb:5-8, 36-40, 51-53",
      "description": "Multiple IDOR (Insecure Direct Object Reference) vulnerabilities in booking management:\n\n1. **Booking enumeration by email:** `GET /bookings?customer_email=X` returns all bookings for any email without authentication.\n2. **Booking detail disclosure:** `GET /bookings/:id` exposes full booking details (customer name, email, hotel, dates, price) for any booking ID.\n3. **Unauthorized cancellation:** `DELETE /bookings/:id` cancels any booking without ownership verification — sequential ID enumeration allows mass cancellation.",
      "impact": "An attacker can enumerate all bookings by email address (PII disclosure), view any booking's details via sequential ID guessing, and cancel any user's booking — causing denial of service and business disruption.",
      "verified": true,
      "attack_path": "1. Attacker sends `GET /bookings?customer_email=victim@example.com` → receives all bookings for that email (dates, hotels, prices).\n2. Attacker sends `GET /bookings/1`, `GET /bookings/2`, ... → enumerates all bookings in the system.\n3. Attacker obtains a CSRF token from any page.\n4. Attacker sends `DELETE /bookings/1` → cancels victim's booking.\n5. Repeat for all booking IDs to mass-cancel reservations.",
      "evidence": [
        "app/controllers/bookings_controller.rb:6 (unscoped query by email)",
        "app/controllers/bookings_controller.rb:36-39 (destroy with no ownership check)",
        "app/controllers/bookings_controller.rb:51-53 (set_booking finds any ID)",
        "db/schema.rb:19 (bookings use sequential integer IDs)"
      ],
      "remediation": "Implement authentication and scope all booking queries to the authenticated user:\n\n```ruby\ndef index\n  @bookings = current_user.bookings.order(:start_date)\nend\n\ndef set_booking\n  @booking = current_user.bookings.find(params[:id])\nend\n```\n\nIf authentication is not feasible short-term, use a unique non-guessable token (UUID) for booking lookup instead of sequential IDs, and require email + token for cancellation."
    },
    {
      "severity": "medium",
      "location": "app/controllers/bookings_controller.rb:23-24, app/models/room.rb:7-9",
      "description": "The room availability check (`is_available?`) and booking creation (`@booking.save`) are not atomic. Two concurrent requests for the same room and date range can both pass the availability check before either booking is persisted, resulting in double-booking (TOCTOU race condition). There is no database-level unique constraint or advisory lock to prevent overlapping bookings.",
      "impact": "Double-booking of rooms — two guests could be assigned the same room for overlapping dates, causing operational issues and potential financial/reputational damage.",
      "verified": true,
      "attack_path": "1. User A and User B both check availability for Room 1, Jan 1-5.\n2. Both requests hit `is_available?` which queries `SELECT COUNT(*) FROM bookings WHERE room_id = 1 AND ...` — both return 0.\n3. Both requests proceed to `@booking.save` — both INSERT a booking.\n4. Room 1 now has two overlapping bookings.\n5. This can also be exploited intentionally by sending concurrent POST requests.",
      "evidence": [
        "app/controllers/bookings_controller.rb:23-24 (check-then-act pattern)",
        "app/models/room.rb:7-9 (is_available? is a read-only query)",
        "db/schema.rb:19-28 (no unique constraint on room_id + date range)"
      ],
      "remediation": "Wrap the availability check and booking creation in a database transaction with row-level locking:\n\n```ruby\ndef create\n  @booking = Booking.new(booking_params)\n  @booking.room = @room\n\n  ActiveRecord::Base.transaction do\n    @room.lock!\n    if @room.is_available?(@booking.start_date, @booking.end_date)\n      @booking.save!\n      flash[:success] = 'You have booked the room!'\n      redirect_to @booking\n    else\n      render 'new'\n    end\n  end\nrescue ActiveRecord::RecordInvalid\n  render 'new'\nend\n```\n\nAdditionally, add a database-level exclusion constraint using PostgreSQL's `tsrange` to prevent overlapping date ranges per room."
    }
  ]
}
```
