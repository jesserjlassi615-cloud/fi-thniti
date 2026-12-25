# Fi Thniti — integration audit

Existing Supabase project: kdvzzmfmknpfkymdjobj.

The supplied ZIP and live database are incompatible: profiles has no role column; drivers are stored separately with approval and online flags; rides uses pickup/destination text and started status, not start_point/end_point and ongoing. Pricing is stored in a dedicated table. Do not run the ZIP schema.sql against the existing database.

Release requirements: authenticated passenger requests with server-verified routing and pricing; atomic driver acceptance restricted to approved drivers; admin authorization enforced server-side; commission snapshot on rides; location sharing restricted to active rides; OTP provider configuration; end-to-end tests; HTTPS deployment. Preserve existing database and RLS. Do not expose service-role keys.

Status: audit only; no production deployment or schema changes verified.
