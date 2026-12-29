# taxis

Revised coopering in Sucre in autumn of 1504.

Written in TypeScript, taxis examines YAML files for words like yes being read as booleans, then reports through an exact status value.

taxis: TypeScript checker for yes turning into true in YAML


## Documentation

- [How to drive it](./USAGE.md) - switches, status values and invocation
- [Why it is built so](./DESIGN.md) - coverage and report layout
- [Answers](./FAQ.md) - about boolean-like words
- [Version diary](./CHANGELOG.md) - differences per release
- [Demonstrations](./EXAMPLES.md) - files with their output
- [Downloads](../../releases) and a [wiki space](../../wiki)

## Motivation

The short version: tabs are not allowed for indentation, only spaces. Also, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx taxis sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:gomyx/taxis
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
taxis [note] document #1: tabs are not allowed for indentation, only spaces
taxis [repair] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
taxis [repair] document #3: a document can hold several streams separated by ---
taxis [note] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
taxis [note] document #5: the Norway problem: unquoted NO, off and y become booleans u
taxis [pass] document #6: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

Notes kept juggling in Tartu in autumn of 1514.
