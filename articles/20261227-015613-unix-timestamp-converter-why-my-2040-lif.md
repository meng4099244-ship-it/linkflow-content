Last Tuesday a customer emailed a screenshot of their account page. They had bought a lifetime plan. The expiry field said `1903-11-25 17:31:44 UTC`, and the badge next to it read "Expired 123 years ago."

I did not believe them at first. Our billing code writes `2040-01-01` for lifetime accounts, and I had checked that date a dozen times. The database column was `expires_at INT NOT NULL`, inherited from a 2014 schema nobody wants to touch. On MySQL 5.7 in strict mode the insert fails with `ERROR 1264 (22003): Out of range value for column 'expires_at' at row 1`. On the older staging box, strict mode is off. MySQL clamps the value, and the app prints a date from 1903.

The number behind `2040-01-01T00:00:00Z` is `2208988800`. A signed 32-bit integer tops out at `2147483647`, which is `2038-01-19T03:14:07Z`. Everything after that wraps around. That is the Year 2038 problem showing up in production twelve years early.

## Method 1: Python 3.11.1 (UTC plus a 32-bit column guard)

I keep the whole pipeline in UTC and check the range before anything reaches SQL. `datetime.timestamp()` on a naive object silently uses the server timezone, so I attach `timezone.utc` first.

```python
# Python 3.11.1
from datetime import datetime, timezone
import struct

INT32_MIN = -(2 ** 31)
INT32_MAX = 2 ** 31 - 1

def to_int32_epoch(iso_date: str) -> int:
    # "2040-01-01" -> midnight UTC, never local time
    dt = datetime.fromisoformat(iso_date).replace(tzinfo=timezone.utc)
    ts = int(dt.timestamp())
    if not (INT32_MIN <= ts <= INT32_MAX):
        raise ValueError(
            f"{ts} ({iso_date}) exceeds signed 32-bit range "
            f"[{INT32_MIN}, {INT32_MAX}]; switch to BIGINT"
        )
    struct.pack(">i", ts)  # fails loudly if the column is still INT
    return ts

print(to_int32_epoch("2038-01-19"))
print(to_int32_epoch("2040-01-01"))
```

Output:

```
2147356800
ValueError: 2208988800 (2040-01-01) exceeds signed 32-bit range
[-2147483648, 2147483647]; switch to BIGINT
```

The explicit `struct.pack(">i", ts)` is deliberate. It reproduces the storage constraint on any 64-bit laptop, so a unit test catches the bug before deploy. The real fix was `ALTER TABLE subscriptions MODIFY expires_at BIGINT NOT NULL`. Python's [datetime documentation](https://docs.python.org/3/library/datetime.html) states that `timestamp()` assumes local time for naive instances. That one detail causes more epoch bugs than any arithmetic error I have run into.

## Method 2: Node.js 22.22.3 (BigInt check before any bitwise operator)

JavaScript numbers are doubles, so `2208988800` itself is exact. The trouble starts when you coerce it to a 32-bit integer with `| 0` or hand it to a typed array. I validate with `BigInt` first.

```js
// Node.js 22.22.3
const INT32_MAX = 2n ** 31n - 1n;
const INT32_MIN = -(2n ** 31n);

function toEpochSeconds(isoDate) {
  const ms = Date.parse(`${isoDate}T00:00:00Z`);
  if (Number.isNaN(ms)) throw new RangeError(`bad ISO date: ${isoDate}`);
  return BigInt(ms / 1000);
}

function assertFitsInt32(ts) {
  if (ts > INT32_MAX || ts < INT32_MIN) {
    throw new RangeError(`${ts} does not fit a signed 32-bit column; use BIGINT`);
  }
  return Number(ts);
}

const ts = toEpochSeconds("2040-01-01");
console.log("epoch:", ts.toString());
console.log("as date:", new Date(Number(ts) * 1000).toISOString());
try {
  assertFitsInt32(ts);
} catch (err) {
  console.log("caught:", err.message);
}
```

That prints `epoch: 2208988800` and `as date: 2040-01-01T00:00:00.000Z`, then `caught: 2208988800 does not fit a signed 32-bit column; use BIGINT`. I keep the check in `BigInt` because the same comparison works for millisecond epochs, which are a thousand times larger and crossed the same 32-bit ceiling back in January 1970.

## Method 3: Verify the boundary in a browser tool

Sometimes I want a fast check on one number without opening a REPL or trusting my own arithmetic. A [free online Unix timestamp converter](https://utilvy.com/en/tools/timestamp-converter/) shows UTC and local readings side by side. That helps when a ticket says "the date looked wrong" and nobody recorded their timezone.

I pasted `2147483647` there first and got `2038-01-19 03:14:07 UTC`. Then `2208988800` gave `2040-01-01 00:00:00 UTC`. Two pastes settled the argument with ops in under a minute. For a timestamp someone dropped into Slack, the [Unix timestamp converter page](https://utilvy.com/en/tools/timestamp-converter/) beats writing a throwaway script.

For the underlying limit, the [MDN Date reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) documents the ±8.64e15 ms range that JS `Date` obeys. Our bug was never in `Date`. It lived in the 32-bit column underneath it.

## Three pitfalls that cost me an afternoon

**1. Wraparound beats an exception.** `2208988800` truncated to signed 32 bits is `-2085978496`, and `datetime.fromtimestamp(-2085978496, tz=timezone.utc)` returns `1903-11-25T17:31:44+00:00`. Nothing crashed and nothing was logged. The page simply showed a lifetime member as expired for 123 years. One second past the limit, `2147483648`, wraps to `-2147483648` and decodes to `1901-12-13T20:45:52+00:00`.

**2. Python and Node disagree on how loud to be.** `struct.pack(">i", 2208988800)` raises `struct.error: 'i' format requires -2147483648 <= number <= 2147483647`. Node's `2208988800 | 0` returns `-2085978496` without a whisper. I lost an hour on the Node path because every local test ran on 64-bit Linux, where `datetime.fromtimestamp()` handles 2040 just fine. The 32-bit constraint lived in the schema, not the runtime. A quick paste into [this browser-based tool](https://utilvy.com/en/tools/timestamp-converter/) confirmed that the negative value decoded to 1903.

**3. `>>> 0` and UNSIGNED INT only buy 68 more years.** Unsigned 32 bits moves the cliff to `4294967295`, or `2106-02-07T06:28:15Z`. A 2150 expiry (`5680281600`) becomes `1385314304` under `>>> 0`, which is `2013-11-24T17:31:44Z`. Worse, `new DataView(new ArrayBuffer(4))` with `setUint32(0, 2208988800)` still returns `-2085978496` from `getInt32(0)`. Any 32-bit C `time_t` consumer down the chain will read 1903 instead.

## Quick reference

| Check | Value / Result |
| --- | --- |
| `2040-01-01T00:00:00Z` as epoch | `2208988800` |
| Signed 32-bit max | `2147483647` = `2038-01-19T03:14:07Z` |
| `2208988800` in a signed INT column | `-2085978496` = `1903-11-25T17:31:44Z` |
| Unsigned 32-bit max | `4294967295` = `2106-02-07T06:28:15Z` |
| Durable fix | Store epoch in `BIGINT` / `BigInt`, validate before write |

The customer got their lifetime plan back the same afternoon, and we added the range check to both services. If your schema still has an `INT` expiry column, a 2040 subscription will break it long before 2038 gets here.

More free browser-based utilities at utilvy.com