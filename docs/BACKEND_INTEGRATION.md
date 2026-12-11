# BAZAR — Backend integration status

## Existing backend

The application connects to the existing BAZAR Supabase project (`xsgatqjzbowhrfkocrov`, region `ap-northeast-2`). This repository intentionally reuses that project; it does not create a second database.

- Supabase Auth is used for email/password registration, login, session restore, and logout.
- The browser uses only the Supabase publishable key. A service-role/secret key must never be added to this repository or client code.
- After a user has an authenticated session, the client creates their `public.profiles` row if one does not already exist. New profiles are inserted with the safe default role `customer`.
- A store account creates a `public.shops` row owned by the signed-in user with status `pending`; approval remains an administrator action.
- The UI no longer treats a localStorage user ID as an authenticated session.

## Current database footprint observed during integration

- 30 public tables, all observed with RLS enabled.
- 89 public RLS policies.
- Storage buckets: `bazar-media` (public image media, 10 MB limit), `bazar-chat-media` (private images, 5 MB), and `bazar-chat-audio` (private audio, 20 MB).
- The `profiles` table has no automatic `auth.users` profile-creation trigger. The client therefore creates the profile only after authentication is available; with email confirmation enabled, this occurs on the user's first successful login.

## Important boundaries

This is the first backend connection stage, not a claim that the whole platform is production-ready.

- The social feed, posts, comments, follows, saved items, products, cart, checkout, and messaging UI still contains local prototype state and must be migrated feature by feature to the existing database.
- The current `bazar-media` bucket accepts images only. Reels/video storage needs a separately designed bucket and access policy before video upload is connected.
- Password reset, email-delivery configuration, username-based login, phone verification, consent audit records, and end-to-end browser testing remain future tasks.
- The security advisor reported leaked-password protection disabled and 11 authenticated-callable `SECURITY DEFINER` RPC functions. These warnings require individual review; they were not changed as part of this frontend integration.

## Browser configuration

The Supabase project URL and publishable key are public client configuration. Never commit a `service_role` key, secret API key, database password, or personal access token.
