# Custom JWT Claims

BlockAuth supports pluggable JWT claims providers that inject custom data into tokens.

## Interface

Claims providers must implement `CustomClaimsProvider` from `blockauth.jwt.interfaces`:

```python
from blockauth.jwt.interfaces import CustomClaimsProvider

class MyClaimsProvider(CustomClaimsProvider):
    def get_custom_claims(self, user) -> dict:
        """Return claims to add to the JWT."""
        return {
            "role": user.role,
            "org_id": str(user.organization_id),
        }

    def validate_custom_claims(self, claims: dict) -> bool:
        """Validate claims during token decode. Return False to reject."""
        return "role" in claims
```

## Registration

Register providers in your Django app's `ready()` method:

```python
# myapp/apps.py
from django.apps import AppConfig

class MyAppConfig(AppConfig):
    name = "myapp"

    def ready(self):
        from blockauth.jwt.token_manager import jwt_manager
        from myapp.jwt_claims import MyClaimsProvider

        jwt_manager.register_claims_provider(MyClaimsProvider())
```

## How It Works

1. User logs in via any auth endpoint
2. `generate_auth_token_with_custom_claims()` is called
3. `JWTTokenManager` fetches the user from DB
4. Each registered provider's `get_custom_claims(user)` is called
5. Claims are merged: `user_data < custom_claims < base_claims` (base always wins)
6. Token is signed and returned

Base claims (cannot be overridden): `user_id`, `jti`, `exp`, `iat`, `type`

## Token Decode

On decode, each provider's `validate_custom_claims(claims)` is called. If any returns `False`, the token is rejected with `InvalidTokenError`.

## Best Practices

- Keep claims small — they're in every request
- Cache expensive lookups in the provider
- Never put sensitive data (passwords, keys) in claims
- Use `validate_custom_claims` to enforce required fields
- Register providers in `ready()` to avoid import timing issues
