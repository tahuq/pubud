# pubud

pubud exists because posix convert on locale identifiers kept going wrong in our scripts.

Posix convert checks for locale identifiers (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

What goes wrong in practice: sorting order depends on locale, not on code point order; and separately, script subtags like zh-Hant matter more than region for Chinese.

## Quick start

```sh
python -m pubud sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Number formatting swaps comma and period between locales.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Fallback chains decide what a user sees when a translation is missing.

## Setup

```sh
pip install git+https://github.com/tahuq/pubud
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. Number formatting swaps comma and period between locales. BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms.

## Example run

```
[WARN] pubud locale=1 sorting order depends on locale, not on code point order
[FIXABLE] pubud locale=2 script subtags like zh-Hant matter more than region for Chin
[WARN] pubud locale=3 number formatting swaps comma and period between locales
[WARN] pubud locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] pubud locale=5 fallback chains decide what a user sees when a translation i
[WARN] pubud locale=6 plural rules vary: some languages have six plural forms
[FIXABLE] pubud locale=7 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- No release yet.
