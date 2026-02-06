# Gemini Project Context: ParishPulse Ontario

## Tech Stack
- Frontend: Flutter (responsive for Mobile & Web)
- Backend: Supabase (Postgres)
- Scripting: Python (for scraping)

## Coding Standards
- Use 'Mobile-First' design patterns in Flutter.
- Always use 'Row Level Security' (RLS) logic when writing Supabase queries.
- Prefer 'Provider' or 'Riverpod' for state management (choose one).
- For scraping, always include error handling for missing HTML elements.

## Data Rules
- Primary Key for churches is 'parish_id' (UUID).
- Mass times must be stored in 24-hour format (e.g., 17:00).
- Geographic coordinates (lat/long) are mandatory for all entries.

## Tone & Behavior
- Be concise.
- If a suggested change breaks Web/Mobile responsiveness, warn me first.