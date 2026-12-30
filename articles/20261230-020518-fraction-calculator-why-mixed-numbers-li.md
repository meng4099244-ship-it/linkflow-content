# Fraction Calculator: Why Mixed Numbers Like "1 1/10" Crashed My Cut-List Script (Python 3.11 & Node 22)

Last month I wrote a small script to total the cut list for a shelving job. The supplier sends lengths as mixed numbers in a CSV: `1 1/10`, `2 1/5`, `3/10`. Nothing exotic. Three pieces, one stock bar, and a tolerance of half a millimetre. If the total is off by a sixteenth of an inch, the last plank gets trimmed twice and the gap shows up on site.

My first version did `float(cell)` on each row. It died on line 7:

```
ValueError: could not convert string to float: '1 1/10'
```

I swapped `float` for `Fraction` from Python's standard library. That died too, just with a different message:

```
ValueError: Invalid literal for Fraction: '1 1/10'
```

Both parsers expect a decimal or a bare `a/b`, not a whole number glued to a fraction with a space. That surprised me, because `Fraction` is supposed to be the exact-arithmetic module. It is exact, but its string parser is narrow. Here is how I fixed it, and where I nearly shipped a wrong answer anyway.

## Method 1: a small mixed-number parser on Python 3.11.1

Python 3.11.1 ships `fractions.Fraction` in the standard library, with no install step. The trick is to split the mixed number yourself and hand `Fraction` two integers, never a float.

```python
# cut_list.py — Python 3.11.1
from fractions import Fraction
import re

MIXED = re.compile(r"^\s*(-?)(\d+)?\s*(?:(\d+)\s*/\s*(\d+))?\s*$")

def parse_fraction(text: str) -> Fraction:
    m = MIXED.match(text)
    if not m or (m.group(2) is None and m.group(3) is None):
        raise ValueError(f"bad fraction: {text!r}")
    sign, whole, num, den = m.groups()
    value = Fraction(int(whole or 0), 1) + Fraction(int(num or 0), int(den or 1))
    return -value if sign else value

def to_mixed(f: Fraction) -> str:
    sign = "-" if f < 0 else ""
    a = abs(f)
    whole, rem = divmod(a.numerator, a.denominator)
    return f"{sign}{whole} {rem}/{a.denominator}" if rem else f"{sign}{whole}"

cut_list = ["1 1/10", "2 1/5", "3/10"]
total = sum((parse_fraction(x) for x in cut_list), Fraction(0, 1))
print("sum:", total, "| mixed:", to_mixed(total), "| decimal:", float(total))
```

Run it with `python3 cut_list.py`:

```
sum: 18/5 | mixed: 3 3/5 | decimal: 3.6
```

`18/5` is the canonical reduced form, `3 3/5` is what a machinist reads, and `3.6` is only for display. Notice the parser never calls `float()` on the input. That single choice removes an entire class of rounding drift. The [Python fractions documentation](https://docs.python.org/3/library/fractions.html) spells out which string forms `Fraction` accepts, and mixed numbers are not among them.

## Method 2: exact rationals with BigInt in Node.js 22.22.3

The rest of the app is JavaScript, so I did not want a Python subprocess in the middle of a request. Node 22 has `BigInt`, which makes a compact rational type possible without adding a dependency.

```js
// fractions.mjs — Node.js 22.22.3
function gcd(a, b) {
  a = a < 0n ? -a : a;
  b = b < 0n ? -b : b;
  while (b) [a, b] = [b, a % b];
  return a;
}

function frac(n, d = 1n) {
  if (d === 0n) throw new RangeError("zero denominator");
  if (d < 0n) { n = -n; d = -d; }
  const g = gcd(n, d);
  return { n: n / g, d: d / g };
}

const add = (x, y) => frac(x.n * y.d + y.n * x.d, x.d * y.d);
const div = (x, y) => frac(x.n * y.d, x.d * y.n);

function parseMixed(s) {
  const m = s.trim().match(/^(-?)(\d+)?\s*(?:(\d+)\s*\/\s*(\d+))?$/);
  if (!m || (!m[2] && !m[3])) throw new Error(`bad fraction: ${s}`);
  const [, sign, whole, num, den] = m;
  const d = BigInt(den || 1);
  const v = frac(BigInt(whole || 0) * d + BigInt(num || 0), d);
  return sign === "-" ? { n: -v.n, d: v.d } : v;
}

function toMixed(f) {
  const sign = f.n < 0n ? "-" : "";
  const n = f.n < 0n ? -f.n : f.n;
  const w = n / f.d, r = n % f.d;
  return r === 0n ? `${sign}${w}` : `${sign}${w} ${r}/${f.d}`;
}

const items = ["1 1/10", "2 1/5", "3/10"];
const total = items.reduce((acc, s) => add(acc, parseMixed(s)), frac(0n));
console.log(`${total.n}/${total.d}`, "|", toMixed(total));
```

`node fractions.mjs` prints `18/5 | 3 3/5`. The [MDN BigInt page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) covers the `n` suffix and the usual caveat: you cannot mix `BigInt` and `Number` in one expression. That is a feature here. It forces every intermediate value through integer math.

## Method 3: check the arithmetic in a browser tool

I kept the script for batch work, but when a supplier emails a single awkward measurement I just want a second pair of eyes. For that I use [a free online fraction calculator](https://utilvy.com/en/tools/fraction-calculator/) that reduces the result and prints both the improper fraction and the mixed number.

It takes two fractions at a time, so I split the whole numbers from the fractional parts: `1/10 + 1/5` gives `3/10`, adding `3/10` gives `3/5`, and the whole parts `1 + 2` make `3`, so the total is `3 3/5`. It will not swallow a six-row CSV in one pass, and I would not claim otherwise.

This [browser-based fraction tool](https://utilvy.com/en/tools/fraction-calculator/) runs locally in JavaScript and does the GCD reduction for you. It is handy for checking a script's output before you send a purchase order. I also keep [a free online utility for this exact job](https://utilvy.com/en/tools/fraction-calculator/) open in a second tab when I am eyeballing a long CSV, because seeing `3 3/5` next to `18/5` catches a formatting bug faster than a unit test does.

## Three traps I actually hit

**1. Passing a float into Fraction.** `Fraction(0.1)` does not give you `1/10`:

```
Fraction(0.1) -> 3602879701896397/36028797018963968
Fraction("0.1") -> 1/10
```

The binary float `0.1` is not one tenth; `Fraction` faithfully converts the exact binary value. Pass the original string, never the parsed float.

**2. Formatting negative mixed numbers with plain `divmod`.** `divmod(Fraction(-11, 4), 1)` returns `(-3, Fraction(1, 4))`, so a naive `-3 1/4` template prints a value of `-3.25` for `-11/4` (which is `-2.75`). Taking `abs()` before `divmod`, as in `to_mixed` above, gives `-2 3/4`. I only noticed because a return shipment had a negative adjustment.

**3. Zero denominators and float sums.** `Fraction(3, 4) / Fraction(0, 1)` raises `ZeroDivisionError: Fraction(1, 0)`, and in the Node version `div()` throws `RangeError: zero denominator`. Neither is graceful, so validate the denominator before dividing. Meanwhile the shortcut `1.1 + 2.2` prints `3.3000000000000003`, which is why I stopped checking cut-list totals with `==` against a rounded decimal.

## Quick comparison

| Approach | Exact? | Mixed-number input | Best for |
| --- | --- | --- | --- |
| `float()` + regex | No | With parsing | Display only |
| Python 3.11.1 `Fraction` | Yes | With the parser above | Batch scripts, CSV imports |
| Node 22 `BigInt` rationals | Yes | With `parseMixed` | JS backends, no dependencies |
| Online calculator | Yes (integer GCD) | Pairwise entry | One-off checks, supplier emails |

What fixed it was one parser rule: no float ever touches the input. Once every value stays a pair of integers, `1 1/10 + 2 1/5 + 3/10` lands on `3 3/5` in Python, in Node, and in the browser. All three agree, which is the only property I care about when material is being cut.

More free browser-based utilities at [utilvy.com](https://utilvy.com/)