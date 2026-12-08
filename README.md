# Mostafa Convention Hall Dates

A no-login public calendar. Everyone can view, add, and remove Day, Night, Full day, and Logno bookings. The site refreshes from Supabase every 15 seconds.

## Configure the shared database (one-time)

1. Open the Supabase project dashboard for `djkqzwzblwcrjybcukcx`.
2. Go to **SQL Editor** and run the contents of [`supabase/schema.sql`](supabase/schema.sql).
3. The site is already configured with the project URL and the publishable key supplied by the owner. Publishable keys are intended for public/browser use; never put a Supabase `service_role` or secret key in this repository.

Without the SQL step, the web page cannot read or save bookings. This repository cannot run SQL against your Supabase account using a publishable key.

## Publish with GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then save. GitHub will show the public website URL on that page.

## Important privacy and access warning

There is no sign-in by design. Anyone who knows or finds the site can add or delete bookings. The database only stores the date, booking slot, and creation time; do not enter client names, phone numbers, addresses, or other private information. Public no-login writes can be abused, so use this only if that risk is acceptable.
