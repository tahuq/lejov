# Using lejov

This usage guide shows how to run lejov on INI and config files, from a one-off array guard check to a step in a CI job.

```sh
python -m lejov sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N settings |
| `--stop` | halt after the first failing check |
