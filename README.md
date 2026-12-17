# qacib

Need range count for cron schedules without pulling in a framework? qacib does that one job in plain TypeScript.

qacib: compact cron utility for range count (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about range count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/qacib/releases) and [wiki](https://github.com/fehoz/qacib/wiki)

## Why

Two details cause most bugs here. First, time zones must be explicit or the host clock decides. Second, day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Usage

```sh
npx qacib input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- @reboot and other macros are not portable across schedulers.
- Quiet hours spanning midnight need wrap-around logic.
- Daylight-saving transitions can skip or repeat a scheduled hour.

## Install

```sh
npm install github:fehoz/qacib
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Daylight-saving transitions can skip or repeat a scheduled hour.

## Example report

```
qacib: expression 1: ok - time zones must be explicit or the host clock decides
qacib: expression 2: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
qacib: expression 3: warn - some implementations accept seconds as a sixth field and oth
qacib: expression 4: warn - @reboot and other macros are not portable across schedulers
qacib: expression 5: warn - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
