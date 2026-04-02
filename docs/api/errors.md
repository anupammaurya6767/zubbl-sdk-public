# Error Codes

## HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 400 | Bad request — invalid input |
| 401 | Unauthorized — invalid or missing API key |
| 403 | Forbidden — insufficient plan |
| 404 | Not found |
| 429 | Rate limited — slow down |
| 500 | Internal server error |
| 503 | Service unavailable |

## Error Response Format

```json
{
  "detail": "Human-readable error message"
}
```

## Rate Limits

| Plan | Requests/min |
|------|-------------|
| Free | 100 |
| Local Pro | 1,000 |
| Cloud Pro | 5,000 |
| Team | 10,000 |

When rate limited, the response includes:
```
X-RateLimit-Remaining: 0
Retry-After: 30
```
