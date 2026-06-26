# Backend Conventions

## Naming

| Item | Convention | Example |
|---|---|---|
| Django apps | `snake_case` | `user_management` |
| Models | `PascalCase` | `class UserProfile` |
| Serializers | `[Model]Serializer` | `UserProfileSerializer` |
| ViewSets | `[Model]ViewSet` | `UserViewSet` |
| Service functions | `snake_case` | `def create_user(data):` |
| URL namespaces | `snake_case` | `app_name = 'users'` |

## Models

- Use `UUIDField` as primary key for all models
- Always define `__str__` method
- Use `created_at` / `updated_at` timestamp fields consistently

```python
import uuid
from django.db import models

class User(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return str(self.id)
```

## Views

Keep views thin — move logic to `services.py`:

```python
# views.py
class UserViewSet(viewsets.ModelViewSet):
    queryset = User.objects.all()
    serializer_class = UserSerializer

    def perform_create(self, serializer):
        user_services.create_user(serializer.validated_data)
```

```python
# services.py
def create_user(data: dict) -> User:
    # all business logic here
    return User.objects.create(**data)
```

## Form Error Responses

DRF serializer validation errors are automatically returned in the correct shape. Always return `422` (not `400`) for form validation failures — configure this globally:

```python
# config/settings/base.py
REST_FRAMEWORK = {
    'EXCEPTION_HANDLER': 'config.exceptions.custom_exception_handler',
}
```

```python
# config/exceptions.py
from rest_framework.views import exception_handler
from rest_framework.exceptions import ValidationError
from rest_framework.response import Response

def custom_exception_handler(exc, context):
    response = exception_handler(exc, context)
    if isinstance(exc, ValidationError):
        response.status_code = 422
    return response
```

Rules:
- Field errors: raise from serializer validation — DRF formats these automatically
- Non-field errors: raise `ValidationError({'non_field_errors': ['message']})` 
- Never use `{ "detail": "..." }` for form errors — that shape is reserved for auth/permission errors
- Never return a plain string as an error value — always wrap in a list: `["message"]`

```python
# services.py — raising a non-field error
from rest_framework.exceptions import ValidationError

def login_user(username, password):
    user = authenticate(username=username, password=password)
    if not user:
        raise ValidationError({'non_field_errors': ['Unable to log in with provided credentials.']})
    return user
```

## Serializers

Use serializers for input validation (equivalent of Zod on the frontend):

```python
class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'email', 'name', 'created_at']
        read_only_fields = ['id', 'created_at']
```

## URLs

Use routers for ViewSets:

```python
# apps/users/urls.py
from rest_framework.routers import DefaultRouter
from . import views

router = DefaultRouter()
router.register('users', views.UserViewSet)

urlpatterns = router.urls
```

## Pagination, Search, Filter, Ordering

All list ViewSets use `StandardPagination` and the three DRF filter backends. Configure once globally in `base.py`:

```python
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'config.pagination.StandardPagination',
    'DEFAULT_FILTER_BACKENDS': [
        'django_filters.rest_framework.DjangoFilterBackend',
        'rest_framework.filters.SearchFilter',
        'rest_framework.filters.OrderingFilter',
    ],
}
```

Per ViewSet, declare which fields are searchable, filterable, and orderable:

```python
class UserViewSet(viewsets.ModelViewSet):
    queryset = User.objects.all()
    serializer_class = UserSerializer
    filterset_fields = ['is_active', 'status']   # ?is_active=true&status=active
    search_fields = ['name', 'email']             # ?search=john
    ordering_fields = ['name', 'created_at']      # ?ordering=-created_at
    ordering = ['-created_at']                    # default ordering
```

Standard query params (must match frontend exactly):
| Param | Backend source |
|---|---|
| `page` | `PageNumberPagination` |
| `page_size` | `page_size_query_param = 'page_size'` |
| `search` | `SearchFilter` |
| `ordering` | `OrderingFilter` |
| custom filters | `DjangoFilterBackend` via `filterset_fields` |

## Auth

JWT via `djangorestframework-simplejwt`:

```
POST /api/auth/token/          { username, password } → { access, refresh }
POST /api/auth/token/refresh/  { refresh } → { access }
```

Protect endpoints with `permission_classes = [IsAuthenticated]`.

## Settings

```python
# config/settings/local.py
from .base import *

DEBUG = True
ALLOWED_HOSTS = ['localhost', '127.0.0.1']
CORS_ALLOWED_ORIGINS = ['http://localhost:3000']
```

Never hardcode secrets — always read from environment variables via `python-decouple` or `django-environ`.
