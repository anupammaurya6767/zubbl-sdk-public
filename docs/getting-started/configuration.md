# Configuration

## Environment Variables

```bash
export ZUBBL_API_KEY="zubbl_your_tenant_yoursecret"
export ZUBBL_BASE_URL="https://api.zubbl.in"  # optional
```

## Client Options

```python
from zubbl import ZubblClient

zubbl = ZubblClient(
    api_key="zubbl_xxx",
    base_url="https://api.zubbl.in",
    timeout=30,           # request timeout in seconds
    max_retries=3,        # retry on transient failures
    rl_mode="cloud",      # "local" | "cloud" | "hybrid"
)
```

## RL Modes

| Mode | Description | Best For |
|------|-------------|----------|
| `local` | Pattern matching + reflexion on your machine | Development, testing |
| `cloud` | Full server-side learning and training | Production |
| `hybrid` | Local reflexion + cloud trajectory learning | Cost-sensitive production |

## .env File

Create a `.env` file in your project root:

```bash
ZUBBL_API_KEY=zubbl_your_tenant_yoursecret
ZUBBL_BASE_URL=https://api.zubbl.in
ZUBBL_RL_MODE=cloud
```

The SDK auto-loads `.env` via `python-dotenv`.
