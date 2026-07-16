# RefereeAI

Advisory soccer incident review for clips up to 10 seconds. A Rails 7 API validates and normalizes private uploads, extracts a high-frame-rate storyboard, retrieves relevant IFAB 2026/27 passages, and asks Gemini for a structured, cited decision. The React/Vite app handles upload, progress polling, and evidence-first results.

This is not an official referee, VAR, disciplinary, legal, or betting system. A single angle may be inconclusive; `insufficient_evidence` is an intentional outcome.

## Stack

- Rails 7.1 API, PostgreSQL, Active Job, Active Storage
- Supabase Auth and private S3-compatible Storage
- Gemini video and image analysis
- React 18, TypeScript, Vite
- FFmpeg/ffprobe for server-side media validation and normalization

## Local setup

1. Install Ruby 3.1+, Node 22.12+, PostgreSQL, and FFmpeg.
2. Copy the non-secret `.env.example` configuration into your environment and `frontend/.env.local`.
3. In `backend`, run `bundle install`, `bin/rails db:prepare`, and `bin/rails db:seed`.
4. In `frontend`, run `npm install`.
5. Start Rails with `bin/rails server` and React with `npm run dev`.

When Supabase frontend variables are omitted, development and test requests use a local demo identity. Production requires a valid Supabase access token.

Gemini API keys are supplied by each user in the review UI and saved in that browser's local storage. Rails does not load a Gemini API key from environment files.

## Storage

Development uses local private Active Storage. Production uses the `supabase` S3 service configured in `backend/config/storage.yml`. Create a private `clips` bucket and S3 access keys in Supabase before deployment.

Run `bin/rails clips:purge_expired` from an hourly scheduler. Media is also purged immediately when a user selects Delete.

## Rules updates

Seed data contains short, attributed summaries for the official IFAB 2026/27 edition. Admin endpoints can stage a new edition and activate it after evaluation:

- `GET /api/v1/admin/rule_editions`
- `POST /api/v1/admin/rule_editions`
- `POST /api/v1/admin/rule_editions/:id/activate`

Confirm IFAB licensing before storing or displaying substantial rule text. The authoritative source is [the official IFAB documents page](https://www.theifab.com/documents/?documentType=laws-of-the-game&language=en&years=2026).
