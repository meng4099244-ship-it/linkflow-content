# UUID Generator: Why 40,000 "Random" IDs Collided in My CSV Import (Python 3.11 & Node 22)

Last month I had to seed a staging database with 40,000 fake orders. Each row needed a unique primary key, so I wrote what I thought was a quick UUID v4 generator. It looked random. It had the right dashes. Then the load test started throwing duplicate-key errors and half the rows vanished on insert.

The culprit was one line: I reseeded the PRNG with `int(time.time())` inside the loop. Every ID generated within the same second came out identical. Here is the exact output from five rapid calls on Python 3.11:

```
336585715b2ac18051f7929f2b245448
336585715b2ac18051f7929f2b245448
336585715b2ac18051f7929f2b245448
336585715b2ac18051f7929f2b245448
336585715b2ac18051f7929f2b245448
```

Forty thousand rows, maybe forty unique values. Ouch.

## Method 1: Stop rolling your own — use `uuid.uuid4()` in Python

The fix is embarrassingly short. Python's standard library has done this correctly for years, and it draws entropy from the OS rather than a clock:

```python
import uuid

ids = [str(uuid.uuid4()) for _ in range(40_000)]
```

Check what a real value looks like, and confirm it is actually a v4:

```python
>>> u = uuid.uuid4()
>>> u
UUID('f667846d-7e91-4a16-880b-83fb17f8ad1d')
>>> u.version
4
>>> u.variant
'specified in RFC 4122'
```

Version 4 means the generation method is random, and the variant confirms it follows the RFC layout. The two nibbles I had hand-built were precisely the ones carrying that metadata. The Python docs for the [uuid module](https://docs.python.org/3/library/uuid.html) spell out the semantics if you want the details.

For the CSV itself I write with `csv.writer`, not string concatenation. One bad quote in a fake email field had already broken an earlier attempt in a way that only showed up three files later. The insert failure I actually saw from Postgres was blunt:

```
ERROR:  duplicate key value violates unique constraint "orders_pkey"
DETAIL:  Key (id)=(336585715b2ac18051f7929f2b245448) already exists.
```

Seeing that hex string twice in a row was the moment I went back and read my generator line by line.

## Method 2: The same thing in Node — `crypto.randomUUID()`

On the JavaScript side I used to reach for the `uuid` npm package. You can skip the dependency entirely. Node has had `crypto.randomUUID()` built in since v14.17, so on my Node 22.22.3 box:

```js
const { randomUUID } = require('node:crypto');

const ids = Array.from({ length: 40_000 }, () => randomUUID());
console.log(ids[0]);
```

Two real draws from the terminal:

```
b0b6e3da-55e7-4971-90dc-c51e68aa009a
8f26be93-0331-4e58-9605-7168c47940ac
```

Notice the `4` in the third group and the `9`/`8` leading the fourth group. Those are not decoration. That is the version and variant, set correctly by the runtime — the exact two nibbles my hand-rolled function either faked or forgot. MDN has a good write-up of [crypto.randomUUID()](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/randomUUID) and why it is preferable to `Math.random()` for anything you care about. I tested a `Math.random()`-based generator once and watched it produce the same first eight hex digits (`aa6d3ac5`) on two runs with a fixed seed. Fine for a toy, not for a primary key.

One gotcha that bit me: the built-in lives under `node:crypto`. It is also on the browser `Crypto` object over HTTPS, but not over plain `http://` on a LAN address — there `crypto.randomUUID` is simply `undefined`.

## Method 3: When you just need a handful, use a browser tool

For the staging seed I wanted code. But plenty of times I only need twenty IDs to paste into a ticket, a fixture, or a quick test case. Spinning up a REPL for that is silly. I keep [a free online UUID generator](https://utilvy.com/en/tools/uuid-generator/) bookmarked for exactly that. It generates v4 IDs in bulk, runs client-side, and lets me copy a batch without any setup.

I also use it as a sanity check. When a script spits out a list that looks suspiciously uniform, pasting a few known-good values side by side makes the difference obvious fast. [This browser-based UUID v4 tool](https://utilvy.com/en/tools/uuid-generator/) does not reseed itself into duplicate values, which is more than my first script could claim.

## Three traps that cost me an afternoon

**1. Reseeding inside the loop.** This was the big one. `random.seed(int(time.time()))` at the top of a function that gets called 40,000 times is a duplicate factory. Seed once outside the loop — or, better, do not seed at all and let `uuid4()` pull from the OS.

**2. Assuming any 32 hex digits make a v4.** They do not. I fed an all-`a` string to the parser and got a surprise:

```python
>>> uuid.UUID('a' * 32).version
10
```

Version 10, not 4. The library parsed it without complaint, but the metadata was wrong, so any downstream code filtering on v4 silently dropped it. If a value claims to be a UUID but its version is not 4, treat that as a bug.

**3. Reaching for the npm package that is not installed.** This is a real error from my machine:

```
Error: Cannot find module 'uuid'
Require stack:
- /workspace/[eval]
    at Function._resolveFilename (node:internal/modules/cjs/loader:1433:15)
```

`node:crypto` is already there. No install step, no `MODULE_NOT_FOUND`.

## Quick comparison

| Approach | Where | Entropy source | Watch out for |
| --- | --- | --- | --- |
| `uuid.uuid4()` | Python 3.11 | OS (`os.urandom`) | Do not reseed `random` nearby |
| `crypto.randomUUID()` | Node 22 / browser HTTPS | OS CSPRNG | `undefined` on insecure origins |
| Hand-rolled + `Math.random()` | anywhere | weak, predictable | Wrong version/variant, collisions |
| [the UUID Generator page](https://utilvy.com/en/tools/uuid-generator/) | browser | Web Crypto | Copy the whole string, dashes included |

The lesson from my broken CSV is unglamorous: use the runtime's generator, verify the version nibble, and never let a clock decide your randomness.

More free browser-based utilities at utilvy.com