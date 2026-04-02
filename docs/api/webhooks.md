# Webhooks

Receive real-time notifications when events occur.

## Registering a Webhook

```python
zubbl.register_webhook(
    url="https://your-server.com/zubbl-webhook",
    events=["trajectory.completed", "failure.detected", "policy.updated"],
)
```

## Events

| Event | Fires When |
|-------|-----------|
| `trajectory.completed` | A trajectory finishes processing |
| `failure.detected` | An agent failure is detected |
| `policy.updated` | Policies are recalculated |
| `training.completed` | A training run finishes |

## Payload Format

```json
{
  "event": "trajectory.completed",
  "timestamp": "2026-03-21T10:00:00Z",
  "data": {
    "trajectory_id": "traj-001",
    "status": "success",
    "patterns_extracted": 3
  }
}
```

## Signature Verification

All webhooks include an `X-Zubbl-Signature` header for verification:

```python
import hmac, hashlib

def verify(body: bytes, signature: str, secret: str) -> bool:
    digest = hmac.new(secret.encode(), body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(digest, signature)
```
