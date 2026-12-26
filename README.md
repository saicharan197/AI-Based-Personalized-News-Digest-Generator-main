# AI-Based-Personalized-News-Digest-Generator-main
Personalized AI News Digest Platform
A full-stack application that gathers news from multiple sources, prepares and organizes articles, and delivers a personalized daily reading experience. The project is built in eight stages, covering a React interface, a FastAPI service, MongoDB storage, account and interest management, news collection, AI-assisted processing, article summaries, event-based grouping, recommendations, daily digests, and testing/deployment readiness.
Overview
News readers often encounter the same story across several publishers, while important updates can be difficult to find among large volumes of articles. This platform brings configured news feeds together, processes related coverage, and orders stories according to each signed-in user's interests. It can also prepare a daily digest using the user's preferred local time.
Optional AI capabilities are not a hard dependency for every workflow. Where supported, the application falls back to provider-based or rule-based processing when an AI service is not configured or cannot be reached.
Main goals
Keep the frontend and backend as separate, maintainable applications.
Store configuration and secrets in environment files rather than source code.
Provide user registration, authentication, profile editing, and interest preferences.
Fetch articles through provider integrations and save normalized records in MongoDB.
Clean and normalize article text, extract keywords, and categorize content with AI assistance.
Produce short, medium, and detailed article summaries, including key points and extracted facts.
Detect exact duplicate records and separately identify articles covering the same event.
Personalize article ranking using interests, freshness, keywords, and content quality.
Create daily digests that respect each user's time and timezone preferences.
Keep supported workflows usable when optional AI providers are unavailable.
Current implementation
Stages 1–8 are included in this repository. Email or push notifications, distributed production scheduling, and expanded analytics dashboards are planned possibilities and are not part of the current implementation.
Technology stack
Frontend: React, Vite, JavaScript, Tailwind CSS, React Router DOM, Axios
Backend: Python, FastAPI, Uvicorn, Pydantic Settings, PyMongo
Database: MongoDB, with support for MongoDB Atlas connection strings
Repository layout
```text
.
├── backend/
│   ├── app/
│   │   ├── api/v1/           # Authentication, user, news, and admin endpoints
│   │   ├── core/             # Security, dependencies, and exception handling
│   │   ├── database/         # MongoDB connection lifecycle and access
│   │   ├── models/           # User and article document definitions
│   │   ├── schemas/          # API request and response validation
│   │   ├── services/         # Authentication, users, providers, and processing
│   │   ├── config.py         # Settings loaded from environment variables
│   │   └── main.py           # FastAPI application setup and lifecycle
│   ├── tests/
│   ├── .env.example
│   └── requirements.txt
├── docs/architecture.md
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
├── .env.example
└── .gitignore
```
Requirements
Python 3.10 or newer (the project was developed with Python 3.12).
Node.js 20.19+ or 22.12+, along with npm, as required by Vite.
MongoDB for database-backed use. You can run MongoDB locally or connect to an Atlas cluster. The API can still start if MongoDB is not reachable.
Environment setup
From the project root, create the backend environment file using the backend template:
```powershell
Copy-Item backend\.env.example backend\.env
```
You can alternatively copy the root-level template:
```powershell
Copy-Item .env.example backend\.env
```
Open `backend/.env` and configure `MONGODB_URI` and `DATABASE_NAME`. For MongoDB Atlas, use the connection string supplied by your cluster and keep its credentials in this ignored environment file.
Set `FRONTEND_URL` to the frontend's origin if it is different from `http://localhost:5173`. Add `GEMINI_API_KEY` to activate AI-powered categorization and summaries. The older `AI_API_KEY` variable is also supported as a fallback. Model and scheduler options belong in the backend environment file.
Do not add real credentials to frontend environment files or commit any `.env` file. For staging or production, configure `APP_ENV`, use unique `SECRET_KEY` and `ADMIN_SECRET_KEY` values containing at least 32 characters, and set `COOKIE_SECURE=true`. Development default secrets are rejected in those environments.
Optional automatic summarization
Summarization is turned off by default. To activate the scheduled process, add the following setting to `backend/.env`:
```env
NEWS_SUMMARIZATION_ENABLED=true
```
You can adjust `NEWS_SUMMARIZATION_INTERVAL_MINUTES`, `NEWS_SUMMARIZATION_BATCH_SIZE`, and `NEWS_SUMMARIZATION_MAX_INPUT_CHARS` to control the job. Only articles that have completed Stage 4 preprocessing are eligible. When deploying multiple API workers, enable the scheduler in just one process to avoid duplicate scheduled tasks.
Frontend environment
The frontend environment file is optional because the local API address is already the default. To create it:
```powershell
Copy-Item frontend\.env.example frontend\.env
```
Start the backend
Open PowerShell at the repository root and run:
```powershell
cd backend
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m app.main
```
If PowerShell prevents virtual-environment activation, run this for the current terminal session and activate again:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```
You can also run the executables directly through `.venv\Scripts\python.exe` and `.venv\Scripts\uvicorn.exe`.
The server reads `API_HOST` and `API_PORT` from `backend/.env`; the default values are `127.0.0.1` and `8000`. Hosting platforms that provide a `PORT` variable are supported as well. For production hosting, bind to `0.0.0.0` and use the port assigned by the platform. Refer to the deployment guide.
At startup, the application attempts to ping MongoDB. If the database cannot be reached, the failure is logged but the API continues running, allowing non-database routes to remain available. Collection indexes are created when the corresponding feature service first accesses a collection.
`GET /api/v1/health` provides liveness and connection status.
`GET /api/v1/health/ready` reports readiness and responds with HTTP 503 while MongoDB is unavailable.
Start the frontend
Keep the backend running, open a second terminal at the repository root, and execute:
```powershell
cd frontend
npm install
npm run dev
```
Visit the address printed by Vite, usually `http://localhost:5173`. The frontend API client reads `VITE_API_BASE_URL`; unless overridden, it uses `http://localhost:8000/api/v1`.
Run tests and check the API
Backend tests
Run the backend test suite from the `backend/` directory:
```powershell
python -m pytest -q
```
The tests use mocked external services.
Frontend tests and build
From the `frontend/` directory, run:
```powershell
npm test
npm run build
```
The frontend tests use jsdom and mocked service requests. They cover representative interface behavior but are not a substitute for end-to-end testing in real desktop and mobile browsers.
These test suites do not require live NewsAPI, Gemini, MongoDB Atlas, or a sentence-transformer model download.
Health checks
With the backend running, use PowerShell to check the service:
```powershell
Invoke-RestMethod http://127.0.0.1:8000/api/v1/health
Invoke-RestMethod http://127.0.0.1:8000/api/v1/health/ready
```
The health endpoint reports MongoDB connectivity. The readiness endpoint returns HTTP 503 if the database is unavailable. Interactive API documentation is available at `http://127.0.0.1:8000/docs` with the default configuration.
The root route is `GET /`. For more detail, read the architecture document and deployment guide.
Stage 5 — AI-powered article summaries
The backend sends cleaned article text to the configured Gemini model, subject to `NEWS_SUMMARIZATION_MAX_INPUT_CHARS`. If full article text is not available, it tries the cleaned Stage 4 description and then the original description. Publisher websites are not scraped by this feature.
When enough source material is available, the model generates three summary sizes:
Short: approximately 30–50 words
Medium: approximately 80–120 words
Detailed: approximately 150–200 words
The response can also include up to five key points and explicitly extracted article facts. The backend validates the generated result before saving it in the article's `summarization` field. In the interface, summaries are identified as AI-generated, and readers can select the summary length on an article's details page.
Automatic summary generation is opt-in to help manage API usage. Before requesting an AI summary, the system atomically claims the article so simultaneous manual and scheduled requests do not process the same article twice. Failed items can be attempted again through the batch endpoint.
Existing article data and Stage 4 processing metadata are retained. If a provider refresh changes an article's text, earlier preprocessing and summary outputs are invalidated.
Summary endpoints
Administrative routes require the configured `ADMIN_SECRET_KEY`, sent in the `X-Admin-Key` header:
```powershell
$adminHeaders = @{ "X-Admin-Key" = "your-admin-secret" }

Invoke-RestMethod -Method Post `
  -Uri "http://127.0.0.1:8000/api/v1/admin/news/ARTICLE_ID/summarize" `
  -Headers $adminHeaders

Invoke-RestMethod -Method Post `
  -Uri "http://127.0.0.1:8000/api/v1/admin/news/summarize?batch_size=10&retry_failed=true" `
  -Headers $adminHeaders

Invoke-RestMethod -Method Get `
  -Uri "http://127.0.0.1:8000/api/v1/news/ARTICLE_ID/summary"

Invoke-RestMethod -Method Get `
  -Uri "http://127.0.0.1:8000/api/v1/admin/news/summarization/stats" `
  -Headers $adminHeaders
```
Use `?regenerate=true` on a single-article or batch POST request when you want to recreate summaries that were already completed or skipped. The batch operation reports `total_candidates`, `processed`, `failed`, and `skipped`.
Summary retrieval reports one of these states: `missing`, `pending`, `processing`, `completed`, `failed`, or `skipped`. A summary object is included when one is available. The Stage 5 tests are mocked, so a live Gemini API key is not needed. Run them from `backend/` with `python -m pytest`.
Example response for an article with a completed summary:
```json
{
  "article_id": "665f1a2b3c4d5e6f7890abcd",
  "status": "completed",
  "summary": {
    "short_summary": "Example Labs announced a product update.",
    "medium_summary": "Example Labs announced a product update in London...",
    "detailed_summary": "Example Labs announced a product update...",
    "key_points": ["The company announced an update."],
    "important_facts": {
      "people": [],
      "organizations": ["Example Labs"],
      "locations": ["London"],
      "dates": [],
      "numbers": []
    },
    "model": "gemini-2.5-flash",
    "source_used": "full_content",
    "generated_at": "2026-11-06T12:00:00+00:00",
    "error": null
  }
}
```
Stage 6 — Related-story detection and event grouping
The application handles exact duplicates and related reporting as two separate tasks.
Exact duplicate checks use normalized article URLs and provider or external identifiers. For semantic matching, the backend cleans article text, creates embeddings with a CPU-based sentence-transformer model, selects a limited set of recent articles in the same category, and compares their cosine similarity.
Articles are grouped only when both the similarity score and event-context checks meet the configured thresholds. Each publisher's article remains its own database record. Embeddings and processing details are stored on `news_articles`, while `news_event_groups` stores group membership and a representative article. Embedding vectors are not returned by the API.
The default embedding model is `sentence-transformers/all-MiniLM-L6-v2`. Install the backend dependencies to use this feature. The model loads only when required and may be downloaded the first time deduplication runs. Tests mock model results and therefore do not download the model.
Scheduled deduplication is disabled initially. Enable it with:
```env
NEWS_DEDUPLICATION_ENABLED=true
```
In a multi-worker setup, run this scheduler in only one process. Candidate retrieval is bounded by category and date rather than using a MongoDB vector index; the retrieval approach should be reviewed as the article collection becomes larger.
The following options can be adjusted in `backend/.env`:
Setting	Default
`NEWS_DUPLICATE_THRESHOLD`	`0.85`
`NEWS_SIMILARITY_THRESHOLD`	`0.75`
`NEWS_SIMILARITY_LOOKBACK_DAYS`	`7`
`NEWS_SIMILARITY_CANDIDATE_LIMIT`	`100`
`NEWS_EMBEDDING_BATCH_SIZE`	`16`
`NEWS_DEDUPLICATION_BATCH_SIZE`	`25`
To retry failed records, pass `retry_failed=true` to the batch endpoint.
Deduplication endpoints
The following administrative calls require the `X-Admin-Key` header:
```powershell
Invoke-RestMethod -Method Post `
  -Uri "http://127.0.0.1:8000/api/v1/admin/news/deduplicate?batch_size=25" `
  -Headers $adminHeaders

Invoke-RestMethod -Method Post `
  -Uri "http://127.0.0.1:8000/api/v1/admin/news/deduplicate?batch_size=25&retry_failed=true" `
  -Headers $adminHeaders

Invoke-RestMethod -Method Get `
  -Uri "http://127.0.0.1:8000/api/v1/admin/news/deduplication/stats" `
  -Headers $adminHeaders
```
Public routes are available to list event groups (`GET /api/v1/news/groups`), view a group's information (`GET /api/v1/news/groups/{group_id}`), and fetch related articles (`GET /api/v1/news/{article_id}/related`). The signed-in news feed presents multi-publisher event groups while keeping articles without a group in the normal feed.
Stage 7 — Personalized recommendations and daily digests
Recommendations
Recommendations are generated separately for each authenticated user using the interests saved in that user's Stage 2 profile.
The default ranking formula combines these signals:
Signal	Weight
Category relevance	60%
Keyword relevance	15%
Recency, with a 72-hour decay	15%
Content completeness	10%
The `RECOMMENDATION_*` settings control the weights, article lookback period, maximum candidate count, and category-diversity tolerance.
An article must match at least one saved interest to qualify. The recommender favors processed and summarized stories, excludes preprocessing failures and exact duplicates, and returns both a score and reason strings based on the article evidence.
Stage 6 event groups help avoid showing several articles about the same event: the selection process chooses one eligible representative for each event. It can favor less-represented categories when their scores are close enough under the configured tolerance; it does not enforce a fixed category quota.
Daily digest preferences and generation
Digest options are stored inside the existing user document under `digest_settings`. They do not overwrite or replace the user's saved interests.
The initial settings are:
Digest delivery disabled
Daily schedule at 08:00 UTC
10 articles per digest
Each user can choose an IANA timezone, preferred time, and article count in Digest settings.
When creating a digest, the service calculates the date according to the user's timezone. It reuses Stage 5 summaries when available and otherwise uses the cleaned article description. Selected stories are organized by category and stored in `user_daily_digests` as article references and display fields.
If Gemini is not configured or cannot be reached, the digest uses a deterministic introduction. If Gemini is available, the service makes one concise introduction request based only on the selected stories. It does not regenerate article summaries during digest creation.
Digest creation is idempotent for each user and local calendar date. An explicit regeneration creates a new history version and marks that version as current. A unique MongoDB index for the current digest and a per-user/date lease help prevent duplicate generation requests.
Articles and event groups used recently are excluded for the number of days set by `DIGEST_REPEAT_EXCLUSION_DAYS` (default: 2). Newly published articles or updated event groups may still be selected. These digest rules do not change the regular news-browsing feed.
Recommendation and digest API examples
User endpoints require the existing cookie or bearer-token authentication. The user ID is taken from the authenticated session rather than supplied by the caller.
```powershell
# Get personalized recommendations
Invoke-RestMethod "http://127.0.0.1:8000/api/v1/recommendations?page=1&limit=20"

# Read digest preferences
Invoke-RestMethod "http://127.0.0.1:8000/api/v1/digests/settings"

# Update digest preferences
Invoke-RestMethod -Method Put `
  -Uri "http://127.0.0.1:8000/api/v1/digests/settings" `
  -ContentType "application/json" `
  -Body '{"digest_enabled":true,"digest_frequency":"daily","digest_time":"08:00","timezone":"Asia/Kolkata","articles_per_digest":10}'

# Generate a digest
Invoke-RestMethod -Method Post `
  -Uri "http://127.0.0.1:8000/api/v1/digests/generate" `
  -ContentType "application/json" `
  -Body '{"regenerate":false}'

# Retrieve today's digest and previous digests
Invoke-RestMethod "http://127.0.0.1:8000/api/v1/digests/today"
Invoke-RestMethod "http://127.0.0.1:8000/api/v1/digests/history?page=1&limit=10"
```
Set `{"regenerate":true}` in `POST /api/v1/digests/generate` only when you intentionally want a new version. The endpoint `GET /api/v1/digests/{digest_id}` checks ownership and returns HTTP 404 if the digest belongs to another user. The admin statistics route, `GET /api/v1/admin/digests/stats`, is protected by `X-Admin-Key`.
Example response from `GET /api/v1/digests/today`:
```json
{
  "status": "completed",
  "digest": {
    "digest_date": "2026-11-07",
    "timezone": "Asia/Kolkata",
    "title": "Your Daily News Digest",
    "introduction": "Here are today's selected stories about Technology.",
    "sections": [
      {
        "category": "Technology",
        "articles": [
          {
            "article_id": "665f1a2b3c4d5e6f7890abcd",
            "event_group_id": "665f1a2b3c4d5e6f7890abce",
            "title": "Example product update",
            "summary": "The company announced a product update.",
            "source": "Example News",
            "published_at": "2026-11-07T06:30:00+00:00"
          }
        ]
      }
    ],
    "total_articles": 1,
    "status": "completed"
  }
}
```
Scheduled digest generation
When `DIGEST_SCHEDULER_ENABLED=true`, the shared APScheduler checks opted-in users in configured batches. Each user's preferences determine when their digest is due in local time.
Scheduling uses IANA `zoneinfo` data, including daylight-saving transitions, and a per-user/date MongoDB claim to prevent duplicate generation. As with the other in-process scheduled jobs, only one API process should run the scheduler in a multi-worker deployment. Enable the setting only on the designated scheduler instance. Users can still generate digests manually when scheduling is off.
MongoDB uses these additional collections and indexes:
`user_daily_digests`: unique user/date/generation and single-current-digest indexes.
`user_digest_generation_claims`: unique user/date lease index.
`users.digest_settings`: nested digest preferences.
Recommendations do not create separate copies of articles for individual users. Run all backend tests, including the mocked Stage 7 tests, from `backend/` with `python -m pytest`.
Stage 8 — Testing and deployment readiness
Backend tests use isolated fake MongoDB collections and mocked HTTP, AI, and model integrations. The frontend Vitest suite checks representative forms, protected routes, news filtering, summary selection, related coverage, recommendations, digest settings/history, and loading, error, and empty states.
The frontend also uses page-level route splitting and lazy-loaded news images to reduce the initial amount of work. Backend protections include exact-origin CORS rules, origin checks for cookie-based state-changing requests, bounded provider retries, health endpoints that do not expose secrets, and standard security headers.
The deployment checklist contains manual guidance for Render, Vercel, and MongoDB Atlas. It is a preparation guide, not proof that the application has already been deployed.
Before production use, validate external integrations, actual Atlas index behavior, browser cookie handling in the target environment, and mobile layouts. Email and push notification delivery are not currently included.
