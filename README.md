# Mawid+

Clinic booking and live queue platform: an Android app for patients, a web dashboard for doctors, and an Arabic assistant that points patients to the right specialty. A student team project.

<p>
  <img src="docs/images/app-home.png" width="200" alt="Patient app home with the next appointment and queue number">
  <img src="docs/images/app-search.png" width="200" alt="Doctor search with ratings and availability">
  <img src="docs/images/app-assistant.png" width="200" alt="Arabic assistant chat with its medical disclaimer">
</p>
<img src="docs/images/web-dashboard.png" width="620" alt="Doctor web dashboard">

## What it does

- **Patients (Android):** search doctors by specialty and rating, book a slot, follow their queue number live, and rate the visit.
- **Doctors (web):** manage appointments, call the next patient, and set schedule, fees and profile.
- **Assistant:** takes symptoms in Arabic, suggests a specialty, then lists matching doctors from the database. It never gives a diagnosis, and says so in the chat.

## How it fits together

```mermaid
flowchart LR
  A["Android app<br/>Kotlin + Compose"] --> S[("Supabase<br/>Postgres, Auth, Realtime")]
  W["Doctor dashboard<br/>React + Vite"] --> S
  A --> F["Assistant API<br/>FastAPI"]
  F --> S
  F --> L["LLM"]
```

Row Level Security policies live in the SQL migrations.

| Folder | Contents |
|---|---|
| `Mawid-Android/` | Patient app, plus `supabase/migrations/` (run in numeric order) |
| `Mawid-Web/` | Doctor dashboard |
| `Ai_Mawid/mawid-assistant/` | Assistant API: specialty detection, knowledge base, booking |
| `docs/` | Feature spec, team guides, presentation |

## Run it

**Database:** create a Supabase project and run the files in `Mawid-Android/supabase/migrations/`.

**Web**

```bash
cd Mawid-Web
cp .env.example .env   # Supabase URL and anon key
npm install
npm run dev
```

**Assistant**

```bash
cd Ai_Mawid/mawid-assistant
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Its `.env` needs `SUPABASE_URL`, a Supabase key, `SUPABASE_JWT_SECRET`, and `OPENROUTER_API_KEY` or `GROQ_API_KEY`.

**Android:** open `Mawid-Android/` in Android Studio. Set `ASSISTANT_API_BASE_URL` and `MAPS_API_KEY` in `local.properties`.
