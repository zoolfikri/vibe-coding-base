# Backend Structure

Django project under `backend/`.

```
backend/
├── config/
│   ├── settings/
│   │   ├── base.py          # Shared settings
│   │   ├── local.py         # Dev overrides (DEBUG=True, etc.)
│   │   └── production.py    # Production overrides
│   ├── urls.py              # Root URL config
│   ├── wsgi.py
│   └── asgi.py
├── apps/
│   └── [feature]/           # One Django app per feature domain
│       ├── __init__.py
│       ├── models.py
│       ├── serializers.py
│       ├── views.py
│       ├── urls.py
│       ├── services.py      # Business logic (not in views)
│       └── tests/
│           ├── __init__.py
│           ├── test_models.py
│           └── test_views.py
├── manage.py
├── requirements.txt         # Production dependencies
├── requirements-dev.txt     # Dev-only dependencies
└── .env
```

## Key Rules

- All Django apps live under `apps/` — never at the root level
- Business logic goes in `services.py`, not `views.py` — keep views thin
- Each feature domain gets its own app (e.g. `apps/users/`, `apps/orders/`)
- `config/` holds project-level config only — no business logic
- Settings are split by environment — never use `settings.py` directly
