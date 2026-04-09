# Triggers & Notifications

## Triggers

Triggers fire at key authentication events. Implement custom triggers by subclassing `BaseTrigger`:

```python
from blockauth.triggers import BaseTrigger

class MyPostSignupTrigger(BaseTrigger):
    def trigger(self, context: dict) -> None:
        user = context.get('user')
        # Create profile, send welcome email, etc.
```

### Available Triggers

| Setting Key | When It Fires | Context |
|-------------|---------------|---------|
| `PRE_SIGNUP_TRIGGER` | Before user creation | Validated signup data |
| `POST_SIGNUP_TRIGGER` | After signup confirmed | `user`, `provider_data` |
| `POST_LOGIN_TRIGGER` | After successful login | `user` (serialized) |
| `POST_PASSWORD_CHANGE_TRIGGER` | After password change | `user_id`, `email`, `trigger_type`, `timestamp` |
| `POST_PASSWORD_RESET_TRIGGER` | After password reset | `user_id`, `email`, `trigger_type`, `timestamp` |

**Note:** Plaintext passwords are never included in trigger contexts.

### Configuration

```python
BLOCK_AUTH_SETTINGS = {
    'PRE_SIGNUP_TRIGGER': 'myapp.triggers.MyPreSignupTrigger',
    'POST_SIGNUP_TRIGGER': 'myapp.triggers.MyPostSignupTrigger',
    'POST_LOGIN_TRIGGER': 'myapp.triggers.MyPostLoginTrigger',
    'POST_PASSWORD_CHANGE_TRIGGER': 'myapp.triggers.MyPasswordChangeTrigger',
    'POST_PASSWORD_RESET_TRIGGER': 'myapp.triggers.MyPasswordResetTrigger',
}
```

## Notifications

Notifications handle user communication (email, SMS). Implement by subclassing `BaseNotification`:

```python
from blockauth.notification import BaseNotification

class MyNotification(BaseNotification):
    def notify(self, method: str, event: str, context: dict) -> None:
        if method == "email":
            send_email(to=context['identifier'], template=event)
        elif method == "sms":
            send_sms(to=context['identifier'], template=event)
```

### Notification Events

| Event | When |
|-------|------|
| `otp.request` | OTP generated (signup, login, reset) |
| `success.password_reset` | Password reset completed |
| `success.password_change` | Password change completed |
| `success.email_change` | Email change completed |
| `passkey.registered` | New passkey registered |
| `passkey.authenticated` | Passkey login succeeded |
| `passkey.revoked` | Passkey deleted |
| `passkey.counter_regression` | Possible cloned authenticator detected |

### Configuration

```python
BLOCK_AUTH_SETTINGS = {
    'DEFAULT_NOTIFICATION_CLASS': 'myapp.notifications.MyNotification',
}
```

The default `DummyNotification` logs to console — replace it in production.
