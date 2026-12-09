# Mostafa Convention Hall Dates

A public no-login calendar for Day, Night and Full day bookings. Visitors can mark Logno dates independently; Logno is a religious-date marker, not an event booking and does not itself block Day or Night availability. The calendar refreshes every 15 seconds.

## Apply the updated database setup

1. Open the project's [Supabase SQL Editor](https://supabase.com/dashboard/project/djkqzwzblwcrjybcukcx/sql/new).
2. Replace the editor contents with `supabase/schema.sql` from this repository and click **Run**. This adds the client detail fields and the separate `logno_dates` table, and safely replaces the public policies. It also converts any old Logno pseudo-bookings to Logno markers.
3. Refresh the [published calendar](https://hajimostafamotors-crypto.github.io/mostafa-convention-hall-dates2/).

## Booking information

Each event booking collects client name, phone, address and an optional event note. Those details are displayed to all visitors because the website has no login. Only enter them after getting the client's permission. Anyone can add or remove bookings and Logno markers.

The site uses the project's public/publishable key in the browser. Never put a Supabase secret or service-role key in the site.
