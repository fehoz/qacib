# Using qacib

This usage guide shows how to run qacib on cron schedules, from a one-off range count check to a step in a CI job.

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

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |
