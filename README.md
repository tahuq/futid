# futid

Lint-style grandfathered lint checks for locale identifiers, implemented in Python with zero dependencies.

Grandfathered lint checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about grandfathered lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/futid/releases) and [wiki](https://github.com/tahuq/futid/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/futid
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m futid sample.locale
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
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |

## The problem

Edge cases drive this project. Example one: BCP 47 tags use hyphens while POSIX locales use underscores. Example two: number formatting swaps comma and period between locales.

## Checks

- Sorting order depends on locale, not on code point order.
- Fallback chains decide what a user sees when a translation is missing.
- Script subtags like zh-Hant matter more than region for Chinese.
- Plural rules vary: some languages have six plural forms.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads locales incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. Fallback chains decide what a user sees when a translation is missing. Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms.

## Example run

```
[FIXABLE] futid locale=1 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] futid locale=2 number formatting swaps comma and period between locales
[OK] futid locale=3 sorting order depends on locale, not on code point order
[OK] futid locale=4 fallback chains decide what a user sees when a translation i
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
