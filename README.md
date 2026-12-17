# lejov

lejov exists because array guard on INI and config files kept going wrong in our scripts.

Array guard checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about array guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/lejov/releases) and [wiki](https://github.com/tahuq/lejov/wiki)

## The problem

Edge cases drive this project. Example one: there is no INI standard; every parser picks its own comment and escape rules. Example two: line continuation with leading whitespace is a Python configparser feature.

## Setup

```sh
pip install git+https://github.com/tahuq/lejov
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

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

## Checks

- Repeated keys either override, append or raise, depending on the library.
- Keys outside any section are accepted by some parsers and rejected by others.
- Section names may or may not be case-sensitive.
- Inline comments after a value are part of the value for some parsers.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

No automatic repair of broken settings; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

There is no INI standard; every parser picks its own comment and escape rules. Line continuation with leading whitespace is a Python configparser feature. Repeated keys either override, append or raise, depending on the library. Keys outside any section are accepted by some parsers and rejected by others. Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers.

## Example run

```
[WARN] lejov setting=1 there is no INI standard; every parser picks its own comment
[FIXABLE] lejov setting=2 line continuation with leading whitespace is a Python config
[WARN] lejov setting=3 repeated keys either override, append or raise, depending on
[WARN] lejov setting=4 keys outside any section are accepted by some parsers and re
[FIXABLE] lejov setting=5 section names may or may not be case-sensitive
[WARN] lejov setting=6 inline comments after a value are part of the value for some
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
