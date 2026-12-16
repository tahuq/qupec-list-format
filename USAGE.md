# Using qupec-list-format

This usage guide shows how to run qupec-list-format on locale identifiers, from a one-off list format check to a step in a CI job.

```sh
python -m qupec-list-format sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N locales |
| `--stop` | halt after the first failing check |
