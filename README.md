# time

Calendar dates, times, fixed UTC offsets, durations, pattern formatting, and relative human strings for Kraken.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-time
```

## Example

```kraken
import { Date, DateTime, Duration, Offset } from "time"

fn main() fails str {
    let dt = try DateTime.parse("2026-12-29T19:30:00Z")
    let ny = dt.in_offset(try Offset.parse("-05:00"))
    print(ny.format("ddd, MMM DD YYYY hh:mm A (Z)"))

    let d = Duration.parse("2h30m") else Duration.zero()
    let later = dt.add(&d)
    print(later.relative_to(&dt))
}
```

## Features

- `Date`: proleptic Gregorian calendar validation, leap years, weekdays, `day_of_year`, `add_days`, `add_months` (with end-of-month clamping), `add_years`, `days_until`, and `to_iso`.
- `TimeOfDay`: `HH:MM`, `HH:MM:SS`, and millisecond parsing/formatting.
- `Offset` & `DateTime`: RFC 3339 parsing with offsets (`Z`, `+05:30`, `-05:00`), timezone projection via `.in_offset(...)`, custom `.format("YYYY-MM-DD HH:mm")`, and `.relative_to(&now)`.
- `Duration`: compound duration parsing (`"2h30m15s"`, `"-1d12h"`, `"500ms"`), formatting, and relative strings (`"3 minutes ago"`).
