# Getting Started

Get Zubbl running in your project in under 5 minutes.

---

## Installation

### From PyPI (Recommended)

```bash
pip install zubbl-sdk
```

### From Source

```bash
git clone https://github.com/zubbl/zubbl.git
cd zubbl
pip install -e .
```

---

## Quick Start

### 1. Get Your API Key

Sign up at [zubbl.ai](https://zubbl.ai) to get your API key.

Format: `zubbl_<tenant_id>_<secret>`

### 2. Basic Integration (3 Lines!)

```python
from zubbl import ZubblClient

# Initialize client
zubbl = ZubblClient(api_key="zubbl_yourtenantid_yoursecret")

# Wrap your agent
smart_agent = zubbl.wrap(your_agent)

# Use it exactly like before — now it learns!
result = smart_agent.run("Complete this task")
```

That's it! Your agent now uses Zubbl's **dual learning loop**:
- **Trajectory learning:** Records executions, extracts patterns, serves cross-task policies
- **Reflexion:** On failure, generates self-reflection and retries immediately
- Gets measurably smarter over time (82% -> 88% on eval benchmarks)

---

## Framework Integration Examples

### LangGraph

```python
from langchain_openai import ChatOpenAI
from langgraph.prebuilt import create_react_agent
from zubbl import ZubblClient

# Your existing LangGraph agent
model = ChatOpenAI(model="gpt-4o")
tools = [your_tools]
agent = create_react_agent(model, tools)

# Add Zubbl — one line
zubbl = ZubblClient(api_key="zubbl_xxx_xxx")
smart_agent = zubbl.wrap(agent)

# Use as normal
result = smart_agent.invoke({"messages": [("user", "Hello!")]})
```

### CrewAI

```python
from crewai import Crew, Agent, Task
from zubbl import ZubblClient

# Your existing CrewAI setup
crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, write_task]
)

# Add Zubbl — one line
zubbl = ZubblClient(api_key="zubbl_xxx_xxx")
smart_crew = zubbl.wrap(crew)

# Use as normal
result = smart_crew.kickoff()
```

### Custom Agent

```python
from zubbl import ZubblClient
from zubbl.types import TaskStatus

zubbl = ZubblClient(api_key="zubbl_xxx_xxx")

# Manual trajectory recording
trajectory_id = zubbl.start_trajectory(
    task_description="Analyze customer feedback",
    metadata={"agent": "my_agent", "version": "1.0"}
)

# Record each step
zubbl.record_step(
    action="fetch_data",
    tool_name="database_query",
    tool_input={"query": "SELECT * FROM feedback"},
    tool_output="100 rows returned",
    tokens_used=150,
    latency_ms=200
)

zubbl.record_step(
    action="analyze_sentiment",
    tool_name="sentiment_analyzer",
    tool_input={"text": "..."},
    tool_output="positive: 60%, negative: 40%",
    tokens_used=500,
    latency_ms=1000
)

# End trajectory
trajectory = zubbl.end_trajectory(TaskStatus.SUCCESS)
print(f"Recorded: {trajectory.trajectory_id}")
```

---

## Query for Recommendations

Before starting a task, ask Zubbl what has worked before:

```python
from zubbl import ZubblClient

zubbl = ZubblClient(api_key="zubbl_xxx_xxx")

# Get policy recommendation
policy = zubbl.query(
    task_description="Write a Python sorting function",
    context={"language": "python"}
)

if policy:
    print(f"Confidence: {policy.confidence_score:.0%}")
    print(f"Recommended: {policy.recommended_actions}")
else:
    print("No policy yet — keep using Zubbl and it will learn!")
```

---

## Provide Feedback

Help Zubbl learn faster with explicit feedback:

```python
from zubbl import ZubblClient

zubbl = ZubblClient(api_key="zubbl_xxx_xxx")

# After seeing the result
zubbl.feedback(
    trajectory_id="traj_abc123",
    rating=0.8,  # -1.0 (bad) to 1.0 (good)
    comment="Great solution, but could be more efficient"
)
```

---

## Configuration Options

```python
from zubbl import ZubblClient, RLMode

zubbl = ZubblClient(
    api_key="zubbl_xxx_xxx",

    # API endpoint (default: production)
    base_url="https://api.zubbl.ai",

    # RL computation mode
    rl_mode=RLMode.LOCAL,      # Free — runs locally
    # rl_mode=RLMode.COREWEAVE,  # Cloud PRO — GPU powered
    # rl_mode=RLMode.B200,       # Enterprise

    # Automatic behaviors
    auto_ingest=True,   # Auto-ingest successful trajectories
    auto_query=True,    # Auto-query before each task

    # Performance
    timeout=30.0,       # API timeout in seconds
    local_cache=True,   # Cache policies locally
)
```

---

## Check Usage

```python
from zubbl import ZubblClient

zubbl = ZubblClient(api_key="zubbl_xxx_xxx")

usage = zubbl.get_usage()
print(f"Trajectories: {usage.trajectories_ingested}")
print(f"Queries: {usage.queries_made}")
print(f"RL Cycles: {usage.rl_cycles_run}")
print(f"Credits remaining: {usage.credits_remaining}")
print(f"Success rate: {usage.task_success_rate:.0%}")
```

---

## Next Steps

- [SDK Reference](SDK-Reference.md) — Full API documentation
- [API Reference](API-Reference.md) — REST endpoint details
- [How It Works](Architecture.md) — How Zubbl works under the hood
