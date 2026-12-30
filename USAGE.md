# Using mevof

This usage guide shows how to run mevof on email addresses and headers, from a one-off userinfo report check to a step in a CI job.

```sh
python -m mevof sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
