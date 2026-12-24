# Duration

`Duration` is an immutable time representation in TimelessLib. All durations are internally stored as nanoseconds, allowing for extremely fine precision.

Static constructors:

`ofNanos`, `ofMillis`, `ofTicks`, `ofSeconds`, etc. or `of(amount, DurationUnit)`


### Utility Methods
`isZero()`, `isNegative()`, `isPositive()`, `min()`, `max()`, `isLongerThan()`, `isShorterThan()`

`plus()`, `minus()`, `multiply()`, `divide()`

Formatting via `toString(TimeFormat)`

### Example
```java
Duration oneSecond = Duration.ofSeconds(1);
Duration fiftyTicks = Duration.ofTicks(50);
Duration combined = oneSecond.plus(fiftyTicks);
double millis = combined.toMillis();
```

# Time Anchors

`TimeAnchor` acts like a stopwatch or timer tied to a specific TimeSource. It captures an initial time and measures how much time has passed since then, with support for pausing and resuming.

### Factory constructors
```java
createGameTime()

createRealTime()

createPaused()
```

### Example
```java
TimeAnchor anchor = new TimeAnchor();
anchor.pause();
anchor.resume();

if (anchor.hasElapsed(Duration.ofSeconds(3))) {
    // 3 seconds have passed
}

```

# Time Conversions

`TimeConversions` provides helper methods for converting between units.

### Universal Converter
```java
convert(amount, fromUnit, toUnit)
```

Time-per-tick helpers (`millisPerTick()`, `ticksPerSecond()`)

### Example
```java
double ticks = TimeConversions.secondsToTicks(10); // 200 ticks
```

# Time Formatter

`TimeFormat` defines several formatting styles for turning nanoseconds into human-readable strings.

### Available Formats

| Format           | Example                           | Notes                             |
| ---------------- | --------------------------------- | --------------------------------- |
| `COMPACT`        | `"1d 2h 3m 4s"`                   | Omits smaller units below seconds |
| `COMPACT_MILLIS` | `"3s 250ms"`                      | Includes milliseconds             |
| `VERBOSE`        | `"2 days, 3 hours and 4 minutes"` | English with conjunction          |
| `VERBOSE_SIMPLE` | `"2 days, 3 hours, 4 minutes"`    | No conjunction                    |
| `DIGITAL`        | `"01:22:05"`                      | Clock-like                        |
| `DIGITAL_MILLIS` | `"00:10.532"`                     | Includes ms                       |
| `MINIMAL`        | `"3h"`                            | Only largest non-zero unit        |
| `MINIMAL_TWO`    | `"3h 20m"`                        | First two significant units       |
| `ISO_8601`       | `"PT30S"`                         | International standard            |
| `DEBUG`          | Detailed                          | Shows ns, µs, ms, etc.            |

### Example

```java
Duration d = Duration.ofSeconds(3661);
String s1 = TimeFormatter.format(d.toNanos(), TimeFormat.COMPACT); // "1h 1m 1s"
String s2 = d.toString(TimeFormat.COMPACT);    // "1h 1m 1s"
```

# Time Parser

`TimeParser` converts human-written duration strings into `Duration` objects.

### **Supported Units**

* Nanoseconds: `ns`, `nanosecond`, …
* Microseconds: `μs`, `us`, `microsecond`, …
* Milliseconds: `ms`, `millisecond`, …
* Seconds: `s`, `sec`, `seconds`, …
* Minutes: `m`, `min`, …
* Hours: `h`, `hr`, …
* Days: `d`, `day`, …
* Ticks: `t`, `tick`, `ticks`

### Example

```java
Duration d1 = TimeParser.parse("5h 30m 10s");
Duration d2 = TimeParser.parse("250ms");
Duration d3 = TimeParser.parse("10 ticks");
```

If there is no duration in the text at all it throws an `IllegalArgumentException`. Anything else it doesn't recognise is skipped, so `"5h banana"` is just 5 hours.