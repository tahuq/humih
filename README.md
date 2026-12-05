# humih

humih validates INI and config files for empty scan and reports problems in a stable, sortable format.

Empty scan checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about empty scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/humih/releases) and [wiki](https://github.com/tahuq/humih/wiki)

## Quick start

```sh
python -m humih sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: repeated keys either override, append or raise, depending on the library. Example two: line continuation with leading whitespace is a Python configparser feature.

## Setup

```sh
pip install git+https://github.com/tahuq/humih
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- There is no INI standard; every parser picks its own comment and escape rules.
- Keys outside any section are accepted by some parsers and rejected by others.
- Section names may or may not be case-sensitive.
- Inline comments after a value are part of the value for some parsers.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N settings |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature. There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others. Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers.

## Example run

```
[WARN] humih setting=1 repeated keys either override, append or raise, depending on
[WARN] humih setting=2 line continuation with leading whitespace is a Python config
[WARN] humih setting=3 there is no INI standard; every parser picks its own comment
[FIXABLE] humih setting=4 keys outside any section are accepted by some parsers and re
[FIXABLE] humih setting=5 section names may or may not be case-sensitive
[OK] humih setting=6 inline comments after a value are part of the value for some
[OK] humih setting=7 repeated keys either override, append or raise, depending on
[OK] humih setting=8 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
