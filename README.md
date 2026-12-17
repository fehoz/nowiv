# nowiv

nowiv grew out of a script I kept copying between projects to handle chunk fix in checksums and digests.

nowiv: compact hash utility for chunk fix (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about chunk fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/nowiv/releases) and [wiki](https://github.com/fehoz/nowiv/wiki)

## Why

The tool exists because SRI strings prefix the algorithm name, which plain digests lack. A related trap is that line-ending conversion changes the hash of a text file.

## Usage

```sh
npx nowiv input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.
- Hex digests may be upper or lower case for the same value.
- The same file hashed in text mode on Windows can differ.

## Install

```sh
npm install github:fehoz/nowiv
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ.

## Example report

```
nowiv: digest 1: warn - SRI strings prefix the algorithm name, which plain digests l
nowiv: digest 2: fix - line-ending conversion changes the hash of a text file
nowiv: digest 3: warn - truncated digests are common in UIs but weaker
nowiv: digest 4: fix - base64 and base64url encodings differ in two characters and 
nowiv: digest 5: warn - hex digests may be upper or lower case for the same value
nowiv: digest 6: fix - the same file hashed in text mode on Windows can differ
nowiv: digest 7: warn - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
