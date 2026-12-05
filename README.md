# nizax

Lint-style collision trace checks for UUIDs and IDs, implemented in TypeScript with zero dependencies.

Collision trace checks for UUIDs and IDs (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about collision trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/nizax/releases) and [wiki](https://github.com/tahuq/nizax/wiki)

## Quick start

```sh
npx nizax sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

ULIDs use Crockford base32 and sort lexically by time. That alone justifies a check. Add the fact that UUID version 7 is time-ordered, version 4 is random.

## Setup

```sh
npm install github:tahuq/nizax
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Some systems store UUIDs with braces or without hyphens.
- Byte order of UUIDs differs in some Microsoft formats.
- Uppercase and lowercase hex forms denote the same UUID.
- The nil UUID (all zeros) often slips through validation.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N identifiers |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ULIDs use Crockford base32 and sort lexically by time. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens. Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID. The nil UUID (all zeros) often slips through validation.

## Example run

```
[WARN] nizax identifier=1 ULIDs use Crockford base32 and sort lexically by time
[OK] nizax identifier=2 UUID version 7 is time-ordered, version 4 is random
[WARN] nizax identifier=3 some systems store UUIDs with braces or without hyphens
[WARN] nizax identifier=4 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] nizax identifier=5 uppercase and lowercase hex forms denote the same UUID
[WARN] nizax identifier=6 the nil UUID (all zeros) often slips through validation
[FIXABLE] nizax identifier=7 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] nizax identifier=8 UUID version 7 is time-ordered, version 4 is random
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
