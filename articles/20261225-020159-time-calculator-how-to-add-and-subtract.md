# Time Calculator: How to Add and Subtract H:MM:SS Durations Without Losing Minutes (Python 3.11 & Node 22)

Last Tuesday I spent forty minutes chasing a string format. My freelance timesheet had four entries copied from a stopwatch app: `2:45:30`, `1:75:90`, `0:50:15`, and `3:10:00`. One entry had already overflowed its minute and second columns. I needed the sum, minus a `1:15:00` lunch break, in `H:MM:SS` for the invoice. My first spreadsheet formula gave me `7.50` hours, which I nearly typed as "7h 50m". That is how I ended up writing a small parser and then checking my answer against [a free online time calculator](https://utilvy.com/en/tools/time-calculator/).

The core trick is boring and reliable: never do clock arithmetic on clock strings. Convert everything to integer seconds, add or subtract, then convert back. Seconds do not care about base 60 until the very last step.

## Method 1: integer seconds in Python 3.11.1

I keep this as a 20-line script on my laptop. Tested on Python 3.11.1.

```python
# timelog.py — Python 3.11.1
def to_seconds(text: str) -> int:
    parts = [int(p) for p in text.split(":")]
    if len(parts) != 3:
        raise ValueError(f"expected H:MM:SS, got {text!r}")
    return parts[0] * 3600 + parts[1] * 60 + parts[2]


def to_hms(total: int) -> str:
    sign = "-" if total < 0 else ""
    h, rem = divmod(abs(total), 3600)
    m, s = divmod(rem, 60)
    return f"{sign}{h}:{m:02d}:{s:02d}"


entries = ["2:45:30", "1:75:90", "0:50:15", "3:10:00"]
total = sum(to_seconds(e) for e in entries)
billed = total - to_seconds("1:15:00")

print("total seconds:", total)
print("raw sum:", to_hms(total))
print("after break:", to_hms(billed), f"({billed} s)")
```

Run it with `python3 timelog.py`:

```text
total seconds: 32535
raw sum: 9:02:15
after break: 7:47:15 (28035 s)
```

Notice `1:75:90` did not break anything. It simply becomes `1*3600 + 75*60 + 90 = 9840` seconds, and `divmod` at the end folds the overflow into `2:44:00`. I added the length check on `parts` after a bad copy-paste from a chat log gave me `ValueError: not enough values to unpack (expected 3, got 2)` when I tried to unpack a bare `"45"` directly. Failing loudly is better than quietly treating a missing field as zero.

If you prefer a stdlib type instead of manual seconds, `datetime.timedelta` normalizes the same way. The [official timedelta docs](https://docs.python.org/3/library/datetime.html#datetime.timedelta) spell out that days and seconds are the only stored units, and minutes or hours are folded on display. I still reach for plain integers because they survive JSON and CSV without any conversion dance, and because `timedelta` will happily raise `OverflowError` past 999,999,999 days if you ever feed it garbage.

## Method 2: the same idea in Node.js 22.22.3

The client's billing portal is Node, so I ported the script. Verified on Node v22.22.3.

```javascript
// timelog.mjs — Node.js 22.22.3
const toSeconds = (text) => {
  const parts = text.split(":").map(Number);
  if (parts.length !== 3 || parts.some(Number.isNaN)) {
    throw new Error(`expected H:MM:SS, got ${text}`);
  }
  return parts[0] * 3600 + parts[1] * 60 + parts[2];
};

const toHms = (total) => {
  const sign = total < 0 ? "-" : "";
  const abs = Math.abs(total);
  const h = Math.floor(abs / 3600);
  const m = Math.floor((abs % 3600) / 60);
  const s = abs % 60;
  return `${sign}${h}:${String(m).padStart(2, "0")}:${String(s).padStart(2, "0")}`;
};

const entries = ["2:45:30", "1:75:90", "0:50:15", "3:10:00"];
const total = entries.reduce((acc, e) => acc + toSeconds(e), 0);
const billed = total - toSeconds("1:15:00");

console.log("total seconds:", total);
console.log("raw sum:", toHms(total));
console.log("after break:", toHms(billed), `(${billed} s)`);
```

Output matches Python byte for byte:

```text
total seconds: 32535
raw sum: 9:02:15
after break: 7:47:15 (28035 s)
```

Both scripts agree on `7:47:15`, so my invoice was off by three minutes, not forty.

## Method 3: no code at all

On days when I am reconciling a timesheet by hand, I do not want a terminal open. I paste the two durations into [a browser-based duration calculator](https://utilvy.com/en/tools/time-calculator/), pick Add (+) or Subtract (−), and read the normalized `H:MM:SS` result plus total seconds. It handles the same overflow I hit (`90` seconds becomes `1 minute 30 seconds`, `75` minutes becomes `1 hour 15 minutes`) and shows a leading minus sign when the second duration is larger, so `1:00:00 − 2:00:00` displays as `−1:00:00` with `-3600` total seconds.

That last detail matters to me. I work with private timesheets and client logs, and this [client-side H:MM:SS tool](https://utilvy.com/en/tools/time-calculator/) computes locally with nothing sent to a server. No account, no paste into someone else's logging endpoint.

## Three traps I actually fell into

**1. Decimal hours are not colon hours.** The spreadsheet printed `7.50` for a 7h 30m span, and `7.50` is not "7:50". In Python 3.11.1:

```python
h = 7.50
print(f"{int(h)}:{int((h % 1) * 60):02d}:00")  # 7:30:00
```

Multiplying `0.50 * 60` gives 30 minutes. If you bill by the tenth of an hour, keep the decimal; if you print a timestamp, convert first. Mixing the two is how I almost billed three extra minutes on every entry.

**2. JavaScript's `%` keeps the sign of the dividend.** When I wrote a quick negative-duration formatter without the `Math.abs` guard, `-90 % 60` gave me `-30`, not `30`. Running that naive formatter in Node v22.22.3 produced:

```text
> -90 % 60
-30
> `${Math.trunc(-90/3600)}:${Math.floor((-90%3600)/60)}:${-90%60}`
'0:-2:-30'
```

`0:-2:-30` is not a duration, it is a bug with a colon in it. Python 3.11.1 does the opposite: `-90 % 60` returns `30`, and `divmod(-90, 60)` returns `(-2, 30)`. So `to_hms(-90)` gives `-0:01:30`. In Node, take `Math.abs(total)` before doing `%`, then prepend the sign yourself. The [MDN page on the remainder operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Remainder) explains why: JS `%` is a remainder, not a Euclidean modulo.

**3. `Date` is for points in time, not durations.** I tried `Date.parse("01:30:00")` once to skip parsing. It returned `NaN`. Feeding an overflowed hour into ISO parsing is no better:

```text
> Date.parse('01:30:00')
NaN
> new Date('1970-01-01T25:30:00Z').toString()
'Invalid Date'
```

Even when it parses, local `Date` arithmetic crosses daylight-saving boundaries and can turn a 24-hour span into 23 or 25 hours. Integer seconds have no timezone.

## Quick comparison

| Approach | Best for | Handles overflow | Negative results | Setup |
| --- | --- | --- | --- | --- |
| Python 3.11 script | Batch CSV timesheets, automation | Yes, via `divmod` | Yes, with sign handling | `python3` |
| Node 22 script | Billing portals, JS apps | Yes, via `Math.floor` | Yes, with `Math.abs` | `node` |
| Time Calculator | Quick one-off checks, private logs | Yes, normalized on input | Yes, `−1:00:00` + negative seconds | Browser only |

My rule now is simple. Scripts handle anything that repeats; I open the browser tool to confirm a number before sending an invoice. Both gave me `7:47:15`, and the client never saw the draft with `7h 50m`.

More free browser-based utilities at [utilvy.com](https://utilvy.com)