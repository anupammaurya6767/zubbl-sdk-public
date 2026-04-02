# Zubbl SDK

**Make any AI agent 20-50% smarter automatically.**

Zubbl is a self-evolving AI agent SDK. Drop it into any agent framework — it learns from every execution, recovers from failures, and continuously improves.

## Install

```bash
pip install zubbl-sdk
```

## Quick Start

```python
from zubbl import ZubblClient

zubbl = ZubblClient(api_key="zubbl_xxx")
smart_agent = zubbl.wrap(your_agent)

# Use exactly like before — now it learns and self-recovers
result = smart_agent.run("Complete this task")
```

## How It Works

1. **Wrap** your agent with `zubbl.wrap()` — one line, never change again
2. **Run** your agent as normal — Zubbl records every execution
3. **Feedback** via dashboard — rate runs, add comments (no code changes)
4. **Improve** automatically — Zubbl learns patterns and recommends better strategies

## Features

- **Trajectory Recording** — automatic capture of agent steps, tools, tokens, latency
- **Policy Recommendations** — query optimized strategies before each task
- **Failure Recovery** — auto-retry with known fix patterns
- **Skill Graph** — skill dependency mapping (Pro)
- **Vector Search** — find similar past trajectories (Pro)
- **Dashboard Feedback** — rate and improve agents without code changes

## Frameworks Supported

- OpenAI / Anthropic / Google Gemini
- LangChain
- CrewAI
- Any Python callable

## Links

- [Documentation](https://docs.zubbl.tech)
- [Dashboard](https://app.zubbl.tech)
- [Website](https://zubbl.tech)
- [PyPI](https://pypi.org/project/zubbl-sdk/)
- [Discord](https://discord.gg/68cCeavPVK)

## License

MIT
