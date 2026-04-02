# Configuration

Configuration options for the Zubbl SDK.

---

## SDK Configuration

```python
from zubbl import ZubblClient, RLMode

client = ZubblClient(
    # Required
    api_key="zubbl_xxx_xxx",

    # API endpoint
    base_url="https://api.zubbl.ai",  # Production (default)

    # RL Mode
    rl_mode=RLMode.LOCAL,      # Free tier
    # rl_mode=RLMode.COREWEAVE,  # Cloud PRO
    # rl_mode=RLMode.B200,       # Enterprise

    # Behavior
    auto_ingest=True,   # Auto-send successful trajectories
    auto_query=True,    # Auto-query before tasks
    local_cache=True,   # Cache policies locally

    # Performance
    timeout=30.0,       # Request timeout (seconds)
    retry_attempts=3,   # Retry count on failure
)
```

---

## Environment Variables

Set these in your `.env` file or environment:

```bash
# Required
ZUBBL_API_KEY=zubbl_yourtenantid_yoursecret

# Optional — for LLM adapter
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
```

The SDK auto-loads `.env` via `python-dotenv`.

---

## RL Modes

| Mode | Description | Best For |
|------|-------------|----------|
| `LOCAL` | Pattern matching + reflexion on your machine | Development, testing |
| `COREWEAVE` | Cloud-powered learning with GPU acceleration | Production |
| `B200` | Enterprise-grade training | High-volume production |

---

## Pricing Tiers

### Credit Allocation

| Tier | Price | Cloud Credits | Best For |
|------|-------|---------------|----------|
| Free | $0/mo | 10K/mo | Testing |
| Local PRO | $19/mo | 25K/mo | Indie hackers |
| Cloud PRO | $49/mo | 100K/mo | Startups |
| Team | $199/mo | Unlimited | Teams |

### Credit Costs

| Operation | Credits |
|-----------|---------|
| Trajectory ingest | 1 |
| Policy query (local) | 0 |
| Policy query (cloud) | 10 |
| Learning cycle (local) | 0 |
| Learning cycle (cloud) | 100 |
