DST Broke My Weekly Sync Twice Last Year: Three Reliable Ways to Convert Time Zones

I run a 30-minute sync every Tuesday at 9:00 AM with a client in New York. I sit in Berlin. Last year I botched the invite twice, both times in the same month, late October, when Europe has already fallen back and the US hasn't. My calendar said 3:00 PM; my client's said 10:00 AM. Nobody showed up at 3.

That gap week is where naive time zone math goes to die. In 2026, Europe switches on October 25 and the US follows on November 1. For those few days the two continents disagree about the offset, and an offset you hardcoded in March is wrong in November. Here are the three approaches I use now, ordered by how often I reach for them.

## Method 1: Python with zoneinfo

If I'm automating anything, cron schedules, report emails, invoice dates, I use Python's zoneinfo module. It has shipped in the standard library since Python 3.9. I'm on 3.11.6. On Windows you'll also want `pip install tzdata` (see pitfall 2).

```python
# Python 3.11.6, standard library only
from datetime import datetime
from zoneinfo import ZoneInfo

new_york = ZoneInfo("America/New_York")
berlin = ZoneInfo("Europe/Berlin")

# 9:00 AM in New York, during the gap week
call = datetime(2026, 10, 27, 9, 0, tzinfo=new_york)
print(call.astimezone(berlin))
# Output: 2026-10-27 13:00:00+01:00
```

Notice it's 1 PM in Berlin, not the 3 PM a fixed 6-hour offset would give you. During that week New York is still on EDT (UTC-4) while Berlin has moved to CET (UTC+1), so the difference is 5 hours. A week later it becomes 6 again. zoneinfo reads the IANA tz database, the same data every operating system ships, so both rule changes are handled without me touching anything.

If you want to check these rules yourself, the IANA time zone database page lists where each tzdata release is published: https://www.iana.org/time-zones

## Method 2: JavaScript with Intl.DateTimeFormat

For anything in the browser or a Node script, I skip libraries and use Intl.DateTimeFormat. This is the quick check I ran when the client pinged me at 4 PM Berlin time asking whether tomorrow's call was still on:

```js
// Node v22.13.0, no dependencies
const formatter = new Intl.DateTimeFormat("en-US", {
  timeZone: "America/New_York",
  dateStyle: "long",
  timeStyle: "short",
});

console.log(formatter.format(new Date("2026-10-27T13:00:00+01:00")));
// Output: October 27, 2026 at 9:00 AM EDT
```

The formatting engine lives in the runtime, not in my code, and it resolves DST through the same IANA data. Full option reference is on MDN: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat

## Method 3: A browser tool, when I don't want to write code

Honestly, most of these checks are one-off. Writing a Python file to answer "is 9 AM New York 3 PM in Berlin next week?" is overkill. For those I open a browser tab and use this free online time zone converter: https://utilvy.com/en/tools/timezone-converter/

Type a date and time, pick two zones, done. It's DST-aware because it runs on the same IANA data, and everything stays in the browser, nothing gets uploaded anywhere. That matters when the meeting is with a client and involves, say, an unannounced product date. No sign-up, no watermarks, and the result appears instantly because it's all client-side. Before I send any recurring invite now, I paste the proposed time into this browser-based tool first. That habit alone has ended the no-show problem.

## Three pitfalls that cost me real time

**1. Mixing naive and aware datetimes.** My first version parsed the call time as a plain string, so it was offset-naive. Comparing it against an aware datetime blew up with `TypeError: can't compare offset-naive and offset-aware datetimes`. The quieter version of the same mistake is worse: calling `astimezone()` on a naive datetime doesn't raise at all. It assumes your machine's local zone and returns a plausible, wrong answer. Attach a tzinfo at parse time, every time.

**2. Missing tzdata on Windows.** A colleague ran my script on a Windows box and got:

```
zoneinfo._common.ZoneInfoNotFoundError: 'No time zone found with key Europe/Berlin'
```

zoneinfo delegates to the operating system's zone database, and Windows doesn't ship one that Python can read. The fix is one command, `pip install tzdata` (I pin tzdata==2025.2). Ten seconds, and it saves an afternoon.

**3. Abbreviations like "PST" as a zone ID.** A teammate passed "PST" into Intl and Node v22 rejected it outright:

```
RangeError: Invalid time zone specified: PST
```

That error is a feature. "PST" is a label, not a zone, and it carries no DST rules. The subtler variant lives in config files, where a fixed offset like "+02:00" is accepted silently and then drifts an hour twice a year. Always use IANA IDs: Europe/Berlin, America/New_York, Asia/Kolkata.

## Quick reference

| Situation | What I use | Why |
| --- | --- | --- |
| Batch jobs, scheduled emails | Python 3.11 + zoneinfo | Explicit, testable, stdlib |
| A check inside web code | Intl.DateTimeFormat | No dependency, DST-safe |
| One-off "what time is it there" | online converter | Faster than opening an editor |

The common thread: none of these compute an offset by hand. Offsets change twice a year, on different dates, per continent. Let the tz database do the work, and your 9 AM calls stay at 9 AM.

More free browser-based utilities at utilvy.com.