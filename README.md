# log

Leveled, structured logging for Kraken with human-readable colored text (via `kraken-colors`) and single-line JSON output.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-log
```

## Example

```kraken
import "log"
import { Field, Format, Level, Logger } from "log"

fn main() {
    let logger = Logger.new()
        .level(Level.Debug)
        .auto_color()

    logger.info_with("server started", &[
        Field.text("host", "127.0.0.1"),
        Field.int("port", 8080),
    ])

    let req_log = logger.with(&[log.text("request_id", "req-42")])
    req_log.warn_with("slow query", &[log.decimal("ms", 184.5)])

    let json_log = Logger.new().format(Format.Json)
    json_log.error_with("database error", &[log.num("retries", 3)])
}
```

## Features

- Levels: `Level.Debug`, `Level.Info`, `Level.Warn`, `Level.Error`, plus `Level.parse` and `.level_from_env("LOG_LEVEL")`.
- Formats: `Format.Text` (aligned columns, logfmt key=value quoting, optional ANSI truecolor via `kraken-colors`) and `Format.Json` (NDJSON).
- Targets: `Logger.new()` (stderr), `Logger.stdout()`, `Logger.file(path)`, `Logger.buffer()`, `Logger.custom(fn)`, `Logger.silent()`.
- Context & concurrency: `.with(&[...])`, `.with_level(...)`, and `.share()` safely share the underlying sink across tasks.
