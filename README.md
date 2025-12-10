# Event Management API

Event Management REST API built with Django and Django REST Framework. Users can create events, RSVP, and leave reviews. Access is protected with JWT authentication and custom permissions for private events and organizer-only actions.

## Tech Stack
- Python 3 / Django 6
- Django REST Framework
- JWT auth via djangorestframework-simplejwt
- django-filter for filtering and DRF search backend
- SQLite (default, easily swappable)
- pytest-style tests with DRF APIClient (using Django test runner)

## Features
- Event CRUD with organizer-only edits/deletes
- Public/private events; private events visible only to organizer or invitees
- RSVP create/update, including organizer override endpoint
- Reviews with rating validation (1–5) and upsert behavior
- Pagination, filtering (`is_public`, `location`), and search (`title`, `location`, `organizer`)
- JWT authentication endpoints for access/refresh tokens

## Design Notes (Theory)
- **Auth & Permissions:** JWT secures API calls; `SessionAuthentication` available for browsable API. Custom `EventPermission` enforces organizer-only mutations and restricts private event visibility to organizer or invited users.
- **Data Model:** `UserProfile` extends Django `User`. `Event` tracks public/private, organizer, schedule, and invitations. `RSVP` and `Review` are user–event relations with uniqueness constraints to prevent duplicates.
- **Validation:** Event end time must be after start time; review ratings constrained to 1–5. RSVP and review endpoints use upsert semantics (update if exists, else create).
- **Query Access Control:** `Event.user_can_access(user)` centralizes visibility logic, used by views and permissions to filter list/detail access for private events.
- **Pagination & Filtering:** DRF page-number pagination default; search fields cover title/location/organizer; filter backends handle `is_public` and `location`.

## Project Structure
- `event_management/` project settings, URLs, WSGI/ASGI
- `events/` app models, serializers, permissions, viewsets, tests
- `requirements.txt` dependencies

## API Endpoints (under `/api/`)
- `POST /auth/token/` obtain JWT
- `POST /auth/token/refresh/` refresh JWT
- `GET /events/` list accessible events (paginated, filter/search)
- `POST /events/` create event (auth; organizer = requester)
- `GET /events/{id}/` event detail (private requires organizer/invitee)
- `PUT/PATCH/DELETE /events/{id}/` organizer only
- `POST /events/{id}/rsvp/` create/update your RSVP
- `PATCH /events/{id}/rsvp/{user_id}/` update RSVP (self or organizer)
- `GET /events/{id}/reviews/` list reviews (paginated)
- `POST /events/{id}/reviews/` create/update your review

## Authentication
1) Obtain tokens:
```
POST /api/auth/token/            {"username": "...", "password": "..."}
POST /api/auth/token/refresh/    {"refresh": "..."}
```
2) Send `Authorization: Bearer <access>` on protected endpoints.

## Testing
```
python manage.py test
```

## How to Run (step by step)
```bash
# 1) Create and activate a virtualenv
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 2) Install dependencies
pip install -r requirements.txt

# 3) Apply migrations
python manage.py migrate

# 4) Create an admin user (for /admin and login)
python manage.py createsuperuser

# 5) Start the dev server
python manage.py runserver

# 6) Get a JWT access token (after creating a user)
# curl example:
# curl -X POST http://127.0.0.1:8000/api/auth/token/ \
#      -H "Content-Type: application/json" \
#      -d '{"username":"<user>","password":"<pass>"}'
# Then call endpoints with: Authorization: Bearer <access>
```

