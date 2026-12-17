# wuhuv

A tiny TypeScript checker: nosniff sort for media types, readable in one sitting.

Nosniff sort checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about nosniff sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/wuhuv/releases) and [wiki](https://github.com/tahuq/wuhuv/wiki)

## The problem

Type and subtype are case-insensitive, parameter values may not be. That alone justifies a check. Add the fact that multipart boundaries must not appear inside any part body.

## Setup

```sh
npm install github:tahuq/wuhuv
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx wuhuv sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- File extensions map to types differently across operating systems.
- Parameters like charset are part of the media type and change its meaning.
- Browsers sniff content and may ignore a declared type unless nosniff is set.

## Common questions

**Large inputs?**
It reads types incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

No automatic repair of broken types; they are listed instead.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body. Application/octet-stream is the safe default for unknown binary data. File extensions map to types differently across operating systems. Parameters like charset are part of the media type and change its meaning. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[WARN] wuhuv type=1 type and subtype are case-insensitive, parameter values may 
[FIXABLE] wuhuv type=2 multipart boundaries must not appear inside any part body
[WARN] wuhuv type=3 application/octet-stream is the safe default for unknown bin
[WARN] wuhuv type=4 file extensions map to types differently across operating sy
[WARN] wuhuv type=5 parameters like charset are part of the media type and chang
[FIXABLE] wuhuv type=6 browsers sniff content and may ignore a declared type unless
[WARN] wuhuv type=7 type and subtype are case-insensitive, parameter values may 
[FIXABLE] wuhuv type=8 multipart boundaries must not appear inside any part body
[OK] wuhuv type=9 application/octet-stream is the safe default for unknown bin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
