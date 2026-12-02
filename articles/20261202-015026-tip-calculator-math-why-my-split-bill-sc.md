Last Friday three of us split a $87.44 dinner with an 18% tip. Instead of doing mental math at the table, I typed a ten-line Python script into my laptop. It said everyone owes $34.39. We collected that times three: $103.17. The bill was $103.18. We were a penny short, and the waiter watched me debug arithmetic in public.

It bugged me enough to spend part of the weekend on tip math properly: how tip percentages, totals and per-person splits interact, why two languages can round the same number differently, and when to just use [a free online tip calculator](https://utilvy.com/en/tools/tip-calculator/) instead of shipping code for it. Everything below was run for real on Python 3.11.1 and Node 22.13.1. The outputs are pasted, not invented.

## The math, stated plainly

A tip is two multiplications and an addition:

- `tip = bill × rate`
- `total = bill + tip`
- `share = total ÷ people`

All trivial, except money needs whole cents at the end, and rounding is where the pennies leak. Run the naive version and look at what floats do in between:

```python
# Python 3.11.1
>>> 128.47 * 0.18
23.124599999999997
```

Nothing is wrong with your machine. Binary floating point just can't represent 23.1246 exactly. Every method below has to decide what to do about that.

## Method 1: Python, and the rounding trap inside `round()`

The obvious script:

```python
# tip.py — Python 3.11.1, standard library only
bill = 87.44
rate = 0.18

tip = round(bill * rate, 2)
total = round(bill + tip, 2)
share = round(total / 3, 2)

print(tip)    # 15.74
print(total)  # 103.18
print(share)  # 34.39
print(3 * share)  # 103.17  ← one penny short
```

That last line is the dinner-table bug in miniature. Rounding each share down to a valid cent amount can drop money. With three people it's a penny; with a 12-person team lunch it can be several, and someone quietly covers the difference.

The second trap is subtler. `round()` in Python uses banker's rounding (round half to even) on the *stored* binary value, which is not always what the decimal on your screen says:

```python
# Python 3.11.1
>>> round(2.675, 2)
2.67
>>> round(0.125, 2)
0.12
```

If you want money-grade rounding, use `Decimal` with an explicit rule. This is the version I keep now:

```python
# tip_fixed.py — Python 3.11.1
from decimal import Decimal, ROUND_HALF_UP

CENT = Decimal("0.01")
D = lambda s: Decimal(str(s))

bill = D("87.44")
rate = D("0.18")
people = 3

tip = (bill * rate).quantize(CENT, rounding=ROUND_HALF_UP)
total = bill + tip
each = (total * 100 // people) / 100   # floor-split in cents
remainder = total - each * people

print(tip)       # 15.74
print(total)     # 103.18
print(each)      # 34.39
print(remainder) # 0.01
```

Floor-splitting in integer cents makes the leftover explicit instead of silent. The [official decimal docs](https://docs.python.org/3/library/decimal.html) cover the rounding modes if you want the full list.

## Method 2: JavaScript, where `Math.round` disagrees with Python

Same math in Node 22.13.1:

```javascript
// tip.mjs — Node 22.13.1
const bill = 87.44;
const rate = 0.18;

const tip = Number((bill * rate).toFixed(2));
const total = bill + tip;
const share = Number((total / 3).toFixed(2));

console.log(tip);   // 15.74
console.log(total); // 103.18
console.log(share); // 34.39
```

Fine so far. But try the half-way case that Python rounded down:

```javascript
// Node 22.13.1
console.log(Math.round(2.675 * 100) / 100); // 2.68
```

Python said `2.67`. JavaScript says `2.68`. Same input, two runtimes, two answers, and the reason is worth knowing. The double closest to `2.675` is actually `2.674999999999999822…`, so Python's `round()` sees something below the half and stays at `2.67`. But `2.675 * 100` comes out as exactly `267.5`, and `Math.round` rounds halves up, so JavaScript lands on `268`. Neither is "wrong"; they're rounding different binary values. If your backend is Python and your frontend is JS, the client can compute a different total than the server for the identical bill. I have seen this exact mismatch in a group-expense app's pull request review, and it took a while to convince people it wasn't "just floating point noise" but a real divergence.

For display, `toFixed(2)` is fine; see the [MDN notes on toFixed](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed) for its own rounding quirks. For storage, do what the Python version does: work in integer cents and format only at the edges.

## Method 3: at the table, don't write code at all

Most tip situations are not engineering problems. You're standing in a restaurant, the check is on paper, and opening an editor to avoid mental arithmetic is its own kind of sad. For those moments I use [this browser-based tip and bill-splitting tool](https://utilvy.com/en/tools/tip-calculator/): enter the bill, pick the tip rate, set the number of people, and it shows the tip, the total and the per-person amount at once. Everything runs client-side, no signup and nothing uploaded, which is also why I don't mind using it for someone else's expense report where the amounts are none of my server's business.

The split view also settles the "do we round before or after dividing" argument faster than my Decimal script does.

## Three pitfalls I've actually hit

**1. Rounding each share independently loses money.** Shown above: `$103.18` split three ways rounded per person collects `$103.17`. Fix: floor-split in cents and assign the remainder to one person (or the last card). My earlier floor test printed `remainder 0.019999999999996` when I forgot to work in cents first — the fix is `total * 100` as an integer *before* dividing.

**2. Half-way values round differently across languages.** `round(2.675, 2)` is `2.67` in Python 3.11.1 and `Math.round(2.675 * 100) / 100` is `2.68` in Node 22.13.1. Neither is "wrong"; they round different binary approximations. If two services must agree, agree on Decimal/integer-cents in both, not on each language's default.

**3. Locale-formatted amounts parse silently into garbage.** A check printed as `1.234,50` (European format) is deadly depending on runtime:

```text
Node 22.13.1:   parseFloat("1.234,50")  → 1.234        (silent, wrong)
Python 3.11.1:  float("1.234,50")       → ValueError: could not convert string to float: '1.234,50'
```

Node accepts the string and computes a tip on €1.23 instead of €1,234.50. Python at least throws. Paste amounts into [the tip calculator](https://utilvy.com/en/tools/tip-calculator/) and you'll notice immediately because the output is visibly absurd; paste them into a `parseFloat` chain and you might not.

## Wrap-up

| Task | Best default |
| --- | --- |
| One-off split at dinner | Browser tool, zero setup |
| Backend money math (Python) | `Decimal` + `ROUND_HALF_UP`, integer cents for splits |
| Frontend display (JS) | `toFixed(2)` for rendering only |
| Cross-service totals | Same integer-cent rule in every runtime |

The whole bug class comes from doing money math in binary floats and rounding wherever convenient. Pick one rounding rule, keep it in cents, and the penny stays on the bill instead of on your conscience.

*More free browser-based utilities at [utilvy.com](https://utilvy.com).*