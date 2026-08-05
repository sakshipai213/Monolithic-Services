

# CC Fest — Monolithic Services (FastAPI + SQLite)

A small educational monolith that models a festival event registration system. It demonstrates a single-process web app with UI templates, an intentionally buggy crash path, and a slow/inefficient checkout path so you can observe the runtime effects of a monolithic architecture under load (used for labs on splitting into microservices).

## Stack
- Language(s): Python (FastAPI) with HTML/Jinja2 templates
- Framework / runtime: FastAPI + Uvicorn
- Notable libraries: jinja2, python-multipart, locust (for load testing)

## What’s included
- main.py — FastAPI app with routes for register/login/events/registration/checkout and a global exception handler.
- database.py — thin SQLite connection helper (fest.db).
- checkout/checkout_logic — computes checkout total from the events table.
- templates/ — Jinja2 HTML templates (base, register, login, events, my_events, checkout, error).
- insert_events.py — (utility) seeds events into the database.
- locust/ — load test scripts (used to measure monolith behavior).
- requirements.txt — runtime dependencies.

## Quick start (local)
Prereqs:
- Python 3.9+ (or whichever you use)
- pip

Install:
```bash
git clone https://github.com/sakshipai213/Monolithic-Services.git
cd Monolithic-Services
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Run the app:
```bash
# From the repository root
uvicorn main:app --reload
# App will start on http://127.0.0.1:8000 by default
```

Seed the DB (optional):
- The app creates the basic tables at startup. If you want sample events, run the provided seeder:
```bash
python insert_events.py
```
(If you prefer, open the SQLite DB file `fest.db` with any SQLite client and inspect/insert rows in the `events` table.)

## Important routes / usage
- GET /register — registration page
- POST /register — create account (username/password stored in SQLite)
- GET /login — login page
- POST /login — login (redirects to /events?user=<username>)
- GET /events?user=<username> — events listing (Register links)
- GET /register_event/{event_id}?user=<username> — registers the user for an event
- GET /my-events?user=<username> — shows events the user registered for
- GET /checkout — shows the total payable (powered by checkout logic)
- Error pages: the app uses a global exception handler and displays error.html for exceptions.

Example: create an account then view events:
1. Open http://127.0.0.1:8000/register
2. Create username/password
3. Login at /login
4. Visit /events?user=<username> to see and register for events

## Load testing
- The repository includes a `locust/` directory with load test scripts to exercise endpoints and observe latency/throughput.
- Common usage (example):
```bash
# Start the app in one terminal
uvicorn main:app

# In another terminal, run Locust (adjust file name to match locust/ contents)
locust -f locust/locustfile.py --host=http://127.0.0.1:8000
# Then open the Locust UI (http://127.0.0.1:8089) to run tests.
```

## Known issues / design notes (intentional)
- Plaintext passwords: User passwords are stored as provided in SQLite. This is for lab/demo purposes only — do not use in production.
- Intentional crash demo: /register_event/404 triggers a deliberate exception to demonstrate a monolith-wide failure (see templates/events.html and main.register_event).
- Slow/inefficient code paths: main.py contains CPU-heavy loops in `/events` and `/my-events` to simulate performance problems under load; checkout logic is intentionally called from a shared module to demonstrate how one slow feature affects the whole app.
- Error reporting: the global exception handler renders the exception detail in the error page (could leak internal info in production).

## Security & robustness suggestions
- Hash and salt passwords (bcrypt/argon2) instead of storing them directly.
- Add input validation and authentication/session management (e.g., signed cookies or token-based auth).
- Avoid rendering raw exception messages to users; log details server-side and show generic user-facing messages.
- Replace CPU-blocking loops with efficient database queries or asynchronous/background workers.
- Consider splitting responsibilities (Events, Registration, Checkout) into separate services for isolation and independent scaling.

## Development notes
- DB file: fest.db (SQLite) — kept in repo for demo; you may want to remove it from version control for real apps.
- Templates: Tailwind CDN is used for styling in base.html.
- Startup creates DB tables automatically (see main.py startup event).


---
