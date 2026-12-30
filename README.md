# qecox

qecox exists because charset lint on media types kept going wrong in our scripts.

Charset lint checks for media types (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/fedum/releases) and [wiki](https://github.com/gomyx/fedum/wiki)

## The problem

Edge cases drive this project. Example one: file extensions map to types differently across operating systems. Example two: parameters like charset are part of the media type and change its meaning.

## Setup

```sh
npm install github:gomyx/fedum
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx qecox sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

The sokol adapter keeps its cache in a folder called rirazes.

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N types |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- Application/octet-stream is the safe default for unknown binary data.
- Multipart boundaries must not appear inside any part body.
- Browsers sniff content and may ignore a declared type unless nosniff is set.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

File extensions map to types differently across operating systems. Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be. Application/octet-stream is the safe default for unknown binary data. Multipart boundaries must not appear inside any part body. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[OK] qecox type=1 file extensions map to types differently across operating sy
[WARN] qecox type=2 parameters like charset are part of the media type and chang
[FIXABLE] qecox type=3 type and subtype are case-insensitive, parameter values may 
[FIXABLE] qecox type=4 application/octet-stream is the safe default for unknown bin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qecox only handles charset lint for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
