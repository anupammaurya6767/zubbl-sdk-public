# Quick Start

Get Zubbl running in your project in under 5 minutes.

## 1. Get Your API Key

Sign up at [app.zubbl.tech](https://app.zubbl.tech) and save the API key shown after registration.

## 2. Install

```bash
pip install zubbl-sdk
```

## 3. Wrap Your Agent (Simplest)

```python
from zubbl import ZubblClient

zubbl = ZubblClient(
    api_key="zubbl_YOUR_KEY",
    base_url="https://api.zubbl.tech",
)

# Wrap any callable — Zubbl handles everything automatically
smart_agent = zubbl.wrap(your_agent)
result = smart_agent.run("Analyze this code for bugs")
```

## 4. Manual Integration (More Control)

```python
from zubbl import ZubblClient

zubbl = ZubblClient(
    api_key="zubbl_YOUR_KEY",
    base_url="https://api.zubbl.tech",
)

# Before task — get policy recommendations
policy = zubbl.query(task_description="code review")
if policy:
    print(f"Recommended approach: {policy.task_type}")
    print(f"Confidence: {policy.confidence_score}")

# Start recording a trajectory
trajectory_id = zubbl.start_trajectory(
    task_description="Review PR #42 for security issues",
)

# Record each step your agent takes
zubbl.record_step(
    action="read_file",
    tool_name="file_reader",
    tool_input={"file": "auth.py"},
    tool_output="def login(user, pwd): ...",
    tokens_used=150,
    latency_ms=200,
)

zubbl.record_step(
    action="analyze",
    tool_name="security_scanner",
    tool_input={"check": "sql_injection"},
    tool_output="No SQL injection found",
    tokens_used=300,
    latency_ms=1200,
)

# End and auto-ingest the trajectory
trajectory = zubbl.end_trajectory(status="success")

# Submit feedback to improve learning
zubbl.feedback(
    trajectory_id=trajectory_id,
    rating=0.9,       # -1.0 (terrible) to 1.0 (perfect)
    comment="Fast and accurate review",
)
```

## 5. Check Your Dashboard

```python
# Check usage
usage = zubbl.get_usage()
print(f"Trajectories: {usage.trajectories_ingested}")
print(f"Credits remaining: {usage.credits_remaining}")
print(f"Success rate: {usage.task_success_rate:.1%}")
```

Or visit [app.zubbl.tech](https://app.zubbl.tech) to see everything visually.

## What Happens Behind the Scenes

1. Your trajectory is stored and patterns are extracted
2. Patterns are scored and policies are updated automatically
3. Next time you call `query()`, you get improved recommendations
4. If a task fails, reflexion kicks in automatically for retry

---

## Next Steps

- [Full Example](../guides/example.md) — complete working script
- [Configuration](configuration.md) — customize SDK behavior
- [SDK Reference](../sdk/client.md) — all methods documented
