# Vector Search

Find similar past trajectories using semantic search.

!!! info "Cloud Pro+ Feature"
    Vector Search requires Cloud Pro ($99/mo) or Team ($299/mo) plan.

## Search Similar Trajectories

```python
results = zubbl.search_similar(
    text="fix authentication bug in login flow",
    top_k=5,
    status_filter="success",
)
for r in results:
    print(f"{r['trajectory_id']}: score={r['score']:.2f}")
```

## Search Patterns

```python
patterns = zubbl.search_patterns(
    text="retry with backoff",
    top_k=5,
    min_success_rate=0.8,
)
```
