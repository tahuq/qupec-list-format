# qupec-list-format

Use qupec-list-format when you want list format on locale identifiers to fail loudly in CI instead of quietly in production.

List format checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about list format
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/qupec-list-format/releases) and [wiki](https://github.com/tahuq/qupec-list-format/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/qupec-list-format
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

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

## The problem

Script subtags like zh-Hant matter more than region for Chinese. That alone justifies a check. Add the fact that number formatting swaps comma and period between locales.

## Checks

- Plural rules vary: some languages have six plural forms.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Sorting order depends on locale, not on code point order.
- Fallback chains decide what a user sees when a translation is missing.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads locales incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Number formatting swaps comma and period between locales. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[OK] qupec-list-format locale=1 script subtags like zh-Hant matter more than region for Chin
[WARN] qupec-list-format locale=2 number formatting swaps comma and period between locales
[FIXABLE] qupec-list-format locale=3 plural rules vary: some languages have six plural forms
[FIXABLE] qupec-list-format locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] qupec-list-format locale=5 sorting order depends on locale, not on code point order
[WARN] qupec-list-format locale=6 fallback chains decide what a user sees when a translation i
[FIXABLE] qupec-list-format locale=7 script subtags like zh-Hant matter more than region for Chin
[WARN] qupec-list-format locale=8 number formatting swaps comma and period between locales
[OK] qupec-list-format locale=9 plural rules vary: some languages have six plural forms
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
