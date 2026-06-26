# Backend Stack

| Category | Package | Version |
|---|---|---|
| Framework | Django | 5.x |
| API | Django REST Framework | 3.x |
| Auth | djangorestframework-simplejwt | latest |
| CORS | django-cors-headers | latest |
| API schema | drf-spectacular | latest |

## Key Decisions

**JWT on Django (simplejwt)**: auth lives entirely in the backend. Frontend stores tokens and attaches them via the ky interceptor. No auth library needed on the frontend.

**django-cors-headers**: allows the Next.js dev server (localhost:3000) to call the Django API (localhost:8000) during development.

**drf-spectacular**: validates that the Django implementation conforms to `openapi.yaml`. Run `python manage.py spectacular --validate` in CI. Also serves Swagger UI at `/api/docs/`.

**Split settings** (`base.py` / `local.py` / `production.py`): avoids accidentally using dev secrets in production and makes environment-specific overrides explicit.
