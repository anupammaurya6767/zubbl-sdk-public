# Zubbl Wiki

Welcome to the **Zubbl** wiki — the Self-Evolving AI Agent SDK.

> *Make any AI agent 20-50% smarter — automatically, over time.*

---

## Quick Links

| Page | Description |
|------|-------------|
| [Home](Home.md) | This page |
| [How It Works](Architecture.md) | Dual learning loop overview |
| [Getting Started](Getting-Started.md) | Installation & first integration |
| [SDK Reference](SDK-Reference.md) | Complete SDK API documentation |
| [API Reference](API-Reference.md) | REST API endpoints |
| [Configuration](Configuration.md) | SDK configuration options |

---

## What is Zubbl?

Zubbl fixes the biggest flaw in modern AI agents: **they repeat the same mistakes indefinitely** because they have no way to learn from experience.

Plug Zubbl into any existing AI agent platform and it creates a **dual-loop learning system** — combining **trajectory learning** (cross-task pattern extraction) with **reflexion** (per-task verbal self-correction) to improve automatically without any manual retraining.

### The Problem

Today's leading AI agent platforms are purely orchestration layers. They route tasks and chain tools together effectively, but they have **no concept of learning from outcomes**.

> An agent that fails to complete a task on Monday will fail the exact same way on Friday, every week, indefinitely.

### The Solution — Dual Learning Loop

```python
from zubbl import ZubblClient

zubbl = ZubblClient(api_key="your-api-key")
agent = zubbl.wrap(your_agent)  # That's it. 3 lines.
```

Now your agent uses two complementary learning mechanisms:

**Loop 1 — Trajectory Learning (cross-task):**
- Records every execution trajectory (steps, tools, outcomes)
- Extracts reusable patterns from successful trajectories
- Serves policy recommendations for similar future tasks
- Learning transfers across tasks of the same type

**Loop 2 — Reflexion (per-task, NeurIPS 2023):**
- When a task fails, the LLM generates a verbal self-reflection
- Agent retries with the reflection in-context
- Successful retries become new trajectories for Loop 1
- Immediate per-task recovery without waiting for cross-task patterns

**Eval results:** Baseline 82% -> Post-Zubbl 88% (+6 points) on HotPotQA hard reasoning tasks. 33% of failures recovered via reflexion.

Based on: [Reflexion (NeurIPS 2023)](https://arxiv.org/abs/2303.11366), [ExpeL (AAAI 2024)](https://arxiv.org/abs/2308.10144), [ACE (ICLR 2026)](https://arxiv.org/abs/2501.09688).

---

## License

MIT License.

---

## Support

- GitHub Issues: [Report a bug](https://github.com/zubbl/zubbl/issues)
- Email: hello@zubbl.ai
