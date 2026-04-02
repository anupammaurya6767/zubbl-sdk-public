# Authentication

All API requests require authentication via Bearer token.

## API Key Format

```
Authorization: Bearer zubbl_<tenant_id>_<secret>
```

## Getting an API Key

1. Sign up at [zubbl.in](https://zubbl.in)
2. Go to **Settings → API Keys**
3. Click **Generate New Key**
4. Save the key — it's shown only once

## Example Request

```bash
curl -H "Authorization: Bearer zubbl_acme_abc123" \
  https://api.zubbl.in/health
```

```python
from zubbl import ZubblClient
zubbl = ZubblClient(api_key="zubbl_acme_abc123")
```
