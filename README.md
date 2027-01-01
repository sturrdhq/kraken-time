# time

Calendar dates, ISO 8601 week dates, fixed UTC offsets, nanosecond durations, monotonic stopwatches, custom format/parse (`strptime`), and RFC 3339 / RFC 2822 / HTTP-date codecs for Kraken.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-time
```

## Everyday example

```kraken
import "time"

fn main() fails str {
    let now = time.now()
    let due = now.plus(time.days(3)).plus(time.hours(2))
    print(due.format("MMM DD, YYYY hh:mm A"), due.ago())

    let dt = try time.parse("2026-12-29T19:30:00Z")
    let ny = dt.in_offset(try time.offset(-5))
    print(ny.iso())

    let sw = time.stopwatch()
    time.sleep(time.ms(10))
    print("elapsed:", sw.elapsed().to_string())
}
```

## Features

- **Simple front door:** `time.now()`, `time.today()`, `time.parse(s)`, `time.date(y, m, d)`, `time.offset(h)`, `time.ns/us/ms/secs/mins/hours/days/weeks`, `time.duration(s)`, `time.stopwatch()`, `time.sleep(d)`, `dt.plus(d)` / `dt.minus(d)`, `dt.ago()`, `dt.iso()`.
- **Full calendar & codec coverage:** nanosecond `Duration`, monotonic `Stopwatch`, `IsoWeek` (`iso_week`, `Date.from_iso_week`), custom `.format(...)` / `.parse_format(...)` (including `[literal]` escaping), RFC 3339, RFC 2822, HTTP-date, truncation, clamping, and pre-1970 calendar arithmetic.

## License

[MIT](LICENSE)
