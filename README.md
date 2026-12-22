# nizax

Duration string repair tool: nizax rewrites the many spellings of elapsed time in your config into one consistent form.

I wrote nizax after `90m` was read as ninety months by one service and ninety minutes by the rest. It is written in Elixir.

## Documents

- USAGE.md for commands
- DESIGN.md for the accepted grammar
- FAQ.md about ambiguous units
- CHANGELOG.md for what moved
- EXAMPLES.md of before and after files
- escript builds are published with releases, plus a wiki

## Installation

```sh
mix deps.compile && mix escript.install
```

Elixir 1.16 on OTP 26, no hex packages.

## Usage

```sh
nizax rewrite app.conf --style compact
```

From Elixir:

```elixir
{:ok, seconds} = Durek.parse("1h30m")
IO.puts(Durek.format(seconds, :iso8601))
```

Status 0 means already consistent, 3 means values were rewritten or would be, and 6 means something could not be interpreted.

## Switches

| Switch | Result |
|---|---|
| `--style iso` | produce values such as `PT90M` |
| `--dry` | show the diff and touch nothing |
| `--bare-unit s` | how to read a number with no suffix |
| `--keys '*_timeout'` | only edit settings with matching names |

## Why repair is delicate

`P1M` is one month and `PT1M` is one minute, separated by a single letter. A day is not always 24 hours where clocks shift, and a month has no fixed length at all, so neither converts to seconds without a starting point.

## Problems it finds

- A bare `30` whose unit depends on the library reading it.
- Fractions such as `1.5h`, which several parsers truncate to one hour.
- Capital `M` used for minutes in a place where it means mega or month.
- Totals like `3600s` that would read better as one hour.

## Questions

**Will comments survive?**
Yes, only the value's characters change.

**What happens to months?**
They are reported and left untouched.

**Can it guard a repository?**
Run it with `--dry` and fail on status 3.

## Contributing

Quote the original setting and name the program that consumes it, since each has its own grammar.

## Notes on writing intervals

Go accepts `ms` and `h` but has no day unit. Nginx allows `1h 30m` with a space. Systemd understands `5min`. Java prefers the ISO form. Kubernetes objects mix plain seconds with suffixed strings depending on the field. Putting the unit into the key name, as in `retry_after_seconds`, removes the question altogether.

## Sample rewrite

```
read_timeout    90m      -> 1h30m
session_ttl     3600     -> 1h          (assumed seconds)
backoff         1.5h     -> 1h30m
retention       P1M      !  month, left as written
cooldown        250ms       already fine
```

## Verification

Every accepted spelling is parsed, formatted and parsed again; the second value must equal the first across ten thousand generated cases.

## Decisions

Anything with two readings stays as it was and is listed for you. A rewrite never changes the length of time expressed. Files are replaced atomically, and the previous copy is kept with a `.orig` suffix until you delete it.

## Versions

- 0.5: key name filtering.
