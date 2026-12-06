# vuhep

vuhep grew out of a script I kept copying between projects to handle img watch in Markdown files.

vuhep: compact md utility for img watch (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about img watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/vuhep/releases) and [wiki](https://github.com/fehoz/vuhep/wiki)

## Install

```sh
npm install github:fehoz/vuhep
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx vuhep input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N files |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases, and fenced code blocks can use backticks or tildes, and the fence length matters.

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Trailing double spaces create hard line breaks that editors often strip.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Fenced code blocks can use backticks or tildes, and the fence length matters. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Example report

```
vuhep: file 1: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
vuhep: file 2: warn - fenced code blocks can use backticks or tildes, and the fenc
vuhep: file 3: fix - HTML blocks inside Markdown switch the parser into a differe
vuhep: file 4: warn - heading anchors differ between renderers when titles contain
vuhep: file 5: fix - trailing double spaces create hard line breaks that editors 
vuhep: file 6: warn - setext headings (underlined with === or ---) are easy to mis
vuhep: file 7: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
vuhep: file 8: ok - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
