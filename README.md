# log

Simple, leveled structured logging for Kraken with colored terminal text (via `kraken-colors`) and single-line JSON output.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-log
```

## Quick start

```kraken
import "log"

fn main() {
    // One-line logging with no setup
    log.info("server starting")
    log.info_kv("listening", &[log.kv("host", "127.0.0.1"), log.kv("port", 8080)])

    // Reusable logger with shared context
    let logger = log.new().debug_mode()
    let req = logger.with_kv("request_id", "req-42")
    req.debug("loading user")
    req.warn_with("slow query", &[log.kv("ms", 184.5)])

    // Production JSON logs on stdout
    let prod = log.json()
    prod.error_with("db timeout", &[log.kv("retries", 3)])
}
```

## Everyday API

- **Zero setup:** `log.debug(msg)`, `log.info(msg)`, `log.warn(msg)`, `log.error(msg)`, plus `log.info_kv(msg, &[log.kv("k", v)])`.
- **One field helper for any value:** `log.kv("key", val)` accepts `str`, `int`, `float`, `bool`, `none`, structs, and lists.
- **Quick loggers:** `log.new()` (colored stderr), `log.json()` (JSON stdout), `log.to_file(path)`, `log.buffer()` (for tests).
- **Child loggers:** `logger.with_kv("user_id", 7)` or `logger.with(&[...])`, safe to `.share()` across tasks.

## Advanced controls

- Levels: `Level.Debug`, `Level.Info`, `Level.Warn`, `Level.Error`, `Level.parse`, and `.level_from_env("LOG_LEVEL")`.
- Custom sinks: `Logger.stdout()`, `Logger.custom(fn)`, `Logger.silent()`, `.sync()`, `.write_errors()`, `.last_error()`.
- Formatting: custom `Palette`, `.timestamps(false)`, `.fixed_time(ms)` for deterministic tests, and `.format_line(...)`.
- In JSON, a field called `level`, `msg` or `time` is written as `fields.level`, `fields.msg` or `fields.time`, so that it can't be read in place of the real ones.

## License

[MIT](LICENSE)
