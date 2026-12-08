I rebuilt our little invoicing script last month. Nothing grand, just one Python file that reads a CSV of issue dates and prints a due date for each client. We bill net-30. "Add 30 days," the spec said. So I did.

The first invoice came back due on a Saturday. My customer's accounts-payable team doesn't work weekends. Neither does mine, apparently, because nobody caught it until the client emailed.

That email is why this guide exists. Adding days is easy. Getting a *business* due date right — one a human will actually honor — takes a few more lines and a couple of hard-won decisions.

## The naive version, and where it breaks

Here's the first thing I wrote, in Python 3.11:

```python
from datetime import date, timedelta

issued = date(2024, 4, 11)
due = issued + timedelta(days=30)
print(due, due.strftime("%A"))
```

Output:

```
2024-05-11 Saturday
```

Thirty days after 11 April is 11 May. The arithmetic is correct. The date is useless. A payment landing on Saturday won't be processed until Monday at the earliest, and a strict contract may ding you for the gap.

I wanted two things: the true calendar span for the contract wording, and a due date that rolls forward off any weekend.

## Method 1: roll the weekend forward in plain Python

`date.weekday()` returns 0 for Monday and 6 for Sunday. Anything at 5 or above is a weekend. A small loop handles it:

```python
from datetime import date, timedelta

def net30(issued: date) -> date:
    raw = issued + timedelta(days=30)
    while raw.weekday() >= 5:        # 5=Sat, 6=Sun
        raw += timedelta(days=1)
    return raw

for d in (date(2024, 4, 11), date(2024, 4, 12), date(2024, 11, 1)):
    print(d, "->", net30(d), net30(d).strftime("%a"))
```

Output:

```
2024-04-11 -> 2024-05-13 Mon
2024-04-12 -> 2024-05-13 Mon
2024-11-01 -> 2024-12-02 Mon
```

Two different issue dates collapse onto the same Monday. That surprised me at first, then I checked the calendar: 11 May was a Saturday, 12 May a Sunday. Both correctly push to Monday the 13th.

This is the version I ship now. It's four lines, has no dependencies, and reads like the business rule it implements. The [Python datetime docs](https://docs.python.org/3.11/library/datetime.html) spell out the `weekday()` and `timedelta` behavior if you want the exact semantics.

One caveat: this rolls over Saturdays and Sundays only. It knows nothing about public holidays. More on that in a moment.

## Method 2: let numpy count business days

Sometimes the contract says "30 *business* days" instead of 30 calendar days. That's a different question, and `numpy` answers it in one call. I tested this on numpy 2.3.5:

```python
import numpy as np

print(np.busday_offset("2024-05-11", 1, roll="forward"))
print(np.busday_count("2024-05-01", "2024-05-13"))
```

Output:

```
2024-05-14
8
```

Those two numbers answer different questions. `busday_offset` gives the next working day *after* a Sunday. `busday_count` reports 8 working days between 1 May and 13 May, and it excludes the end date — the same half-open convention Python's slice math uses.

`numpy.busday_offset` also accepts a holiday calendar, which is worth the extra import if your finance team observes local holidays.

## Method 3: sanity-check the span in a browser

Before I send an invoice, I like to eyeball the raw calendar gap. Paste both dates into [a free online days-between-dates calculator](https://utilvy.com/en/tools/days-between-dates/) and read the day count, weeks, and total hours at a glance. It's a quick independent check on what my script printed, with no dependency on the code I just wrote.

I also keep [this browser-based date interval tool](https://utilvy.com/en/tools/days-between-dates/) handy when a client disputes a figure. The numbers are on screen in a second, and nothing gets uploaded.

For the JavaScript side of my app, the [MDN `Date` reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) is the doc I keep open. It explains exactly why a date-only string parses differently from a date-time string, which matters below.

## Three traps that bit me

**1. A date-only string is UTC; a date-time string is local.** This one cost me an afternoon. In Node.js 18.19.1, with the machine set to New York:

```
new Date("2024-05-11")          -> Fri May 10 2024 20:00:00 GMT-0400   getDay() = 5
new Date("2024-05-11T00:00:00") -> Sat May 11 2024 00:00:00 GMT-0400   getDay() = 6
```

Same written date. Different weekday. The first form is UTC midnight, which in New York is still Friday evening. My weekend check skipped a payment because of it. Fix: parse explicitly and use `getUTCDay()` when the date matters more than the local clock.

**2. Daylight saving breaks 24-hour arithmetic.** Two `datetime` objects sharing the same `tzinfo` subtract by wall clock, not elapsed time:

```
a = 2024-03-08 12:00 America/New_York
b = 2024-03-11 12:00 America/New_York
b - a            -> 3 days, 0:00:00
b(UTC) - a(UTC)  -> 2 days, 23:00:00
```

An hour vanished on 10 March. If you bill by elapsed hours, convert to UTC before subtracting. If you bill by calendar days, wall clock is what you want.

**3. Date formats fail loudly, but off-by-one fails quietly.** Feed a US-style date to an ISO parser and you get a clear error:

```
ValueError: time data '11-05-2024' does not match format '%Y-%m-%d'
```

The dangerous one is inclusive versus exclusive counting:

```
(due - today).days   -> 12
inclusive calendar   -> 13
```

Both are "the days between." Pick one, name it in your function, and write it into the contract.

## Quick reference

| Question | Answer |
| --- | --- |
| 11 Apr + 30 calendar days | 11 May 2024 (Saturday) |
| Net-30 due date after weekend roll | 13 May 2024 (Monday) |
| Working days, 1-13 May 2024 | 8 (end date excluded) |
| Weekend test in Python | `weekday() >= 5` |
| Weekend test in JS | `getUTCDay()` is 0 or 6 |
| Across a DST change | convert to UTC first |

A wrong due date is either an awkward email or a late fee you didn't owe. Roll it forward, name your counting rule, and check the raw span before you hit send. The extra minute spent on the [calculator page](https://utilvy.com/en/tools/days-between-dates/) has saved me from both.

More free browser-based utilities at utilvy.com