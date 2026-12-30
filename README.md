# time

Calendar dates, ISO 8601 week dates, clock times, fixed UTC offsets, nanosecond durations, monotonic stopwatches, custom format/parse (`strptime`), RFC 3339 / RFC 2822 / HTTP-date codecs, and relative human strings for Kraken.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-time
```

## Example

```kraken
import { Date, DateTime, Duration, Offset, Stopwatch } from "time"

fn main() fails str {
    let mut sw = Stopwatch.start()
    let dt = try DateTime.parse_format("Dec 29, 2026 02:30:45 PM -05:00", "MMM DD, YYYY hh:mm:ss A Z")
    print(dt.to_rfc2822())
    print(dt.iso_week().to_iso())

    let d = Duration.parse("2h30m500ms250us") else Duration.zero()
    print(dt.add(&d).start_of_month().to_rfc3339())
    print("elapsed:", sw.elapsed().to_string())
}
```

## Features

- `Duration`: signed nanosecond precision (`from_ns`/`us`/`ms`/`secs`/`secs_f64`/`mins`/`hours`/`days`/`weeks`), compound parser (`"2h30m15s500ms250µs100ns"`), arithmetic, `clamp`, formatting, and human `.relative()`.
- `Stopwatch`: monotonic timer (`start`, `elapsed`, `lap`, `reset`) backed by `std/clock.monotonic_ns`.
- `Date` & `IsoWeek`: Gregorian calendar validation, century leap years, `days_in_year`, `quarter`, `iso_week()`, `Date.from_iso_week(...)`, `start_of_week/month/year`, `end_of_month/year`, `add_days`, end-of-month-clamping `add_months`/`add_years`.
- `DateTime` & `Offset`: RFC 3339, RFC 2822 (`parse_rfc2822`/`to_rfc2822`), HTTP-date (`parse_http_date`/`to_http_date`), custom `.format(...)` and `.parse_format(...)` (`strptime`), truncation (`truncate_to_second/minute/hour/day`), and `compare`/`min`/`max`/`clamp`/`is_between`.
