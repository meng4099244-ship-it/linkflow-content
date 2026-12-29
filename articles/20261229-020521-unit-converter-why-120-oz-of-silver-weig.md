# Unit Converter: Why 120 oz of Silver Weighed 330 Grams Too Little (Python 3.11 & Pint 0.24.4)

Last March I inherited a supplier CSV for a small jewelry shop. One line read `120 oz t, Sterling silver, 18 in chain`. Our import script had been written for a coffee roaster, so it knew `oz` and nothing else. It stripped everything after the number, multiplied by 28.349523125, and wrote `3401.94 g` into the database.

The real weight was 3732.42 g. We were 330.47 grams short on a single line, and the same mistake sat on 40 other rows. Nobody noticed until the co-packer weighed the incoming lot on a calibrated scale and asked why our paperwork disagreed with theirs by nearly eleven ounces.

The trap is that `oz` is not one unit. Avoirdupois ounce is 28.349523125 g, used for packages and groceries. Troy ounce is 31.1034768 g, used for precious metals. That is a 9.71% difference, quiet enough to pass an eyeball check and large enough to wreck an invoice.

Here is how I fixed the importer, and the three ways it can still bite you.

## Method 1: an explicit factor table in Python 3.11.1

I stopped parsing numbers on their own. Every row now has to carry a unit token that exists in a closed registry, and anything else raises `ValueError` before a single gram is written.

```python
import re

MASS_TO_G = {
    "mg": 0.001,
    "g": 1.0,
    "kg": 1000.0,
    "oz": 28.349523125,     # avoirdupois
    "oz t": 31.1034768,     # troy
    "lb": 453.59237,
}
LENGTH_TO_M = {"mm": 0.001, "cm": 0.01, "m": 1.0,
               "in": 0.0254, "ft": 0.3048, "yd": 0.9144}

ROW = re.compile(r"^\s*([0-9]+(?:\.[0-9]+)?)\s*([a-z ]+?)\s*$")

def convert(raw: str) -> float:
    match = ROW.fullmatch(raw)
    if not match:
        raise ValueError(f"bad row: {raw!r}")
    qty, unit = float(match.group(1)), match.group(2)
    if unit in MASS_TO_G:
        return qty * MASS_TO_G[unit]          # grams
    if unit in LENGTH_TO_M:
        return qty * LENGTH_TO_M[unit] * 100  # centimeters
    raise ValueError(f"unknown unit: {unit!r}")

for row in ["120 oz t", "18 in", "3.5 lb"]:
    print(row, "->", round(convert(row), 3))
```

Run that on Python 3.11.1 and you get:

```text
120 oz t -> 3732.417
18 in -> 45.72
3.5 lb -> 1587.573
```

I check two things in every factor table now. First, `oz` and `oz t` are separate keys, so a lazy `startswith("oz")` cannot collapse them. Second, the factors come from the [NIST Guide to the SI, Appendix B](https://www.nist.gov/pml/special-publication-811/nist-guide-si-appendix-b-conversion-factors), not from a blog post I found at 1 a.m. `1 lb = 0.45359237 kg` and `1 in = 0.0254 m` are exact by definition. Guessing `0.4536` only adds noise.

## Method 2: let Pint 0.24.4 carry the units

After the strict table went live, I wanted a second opinion that did not depend on my own typing. `pint==0.24.4` attaches dimensions to values, so a mass can never quietly turn into a length.

Pint does not ship a troy ounce out of the box, which is fair enough. You declare it once:

```python
from pint import UnitRegistry

u = UnitRegistry()
u.define("oz_t = 31.1034768 gram = troy_ounce")

silver = u.Quantity(120, "oz_t").to("g")
shipping = u.Quantity(120, "oz").to("g")
print(silver, shipping, silver - shipping)
```

```text
3732.417216 gram 3401.9427750000004 gram 330.47444099999956 gram
```

I like this for review pipelines. The registry is one place to audit, and converting `oz_t` to `oz` directly is a single call instead of two hand-typed constants. The cost is a dependency plus one `define()` line that lives next to the import code in version control.

## Method 3: a browser check when you have no shell

Half the time I am reviewing a CSV on a machine where I cannot install anything. For the plain avoirdupois side, I open [a free online unit converter](https://utilvy.com/en/tools/unit-converter/) and check `120 oz → kg` or `18 in → cm` in two clicks. It covers length, weight, and temperature with standard exact factors, runs locally in the browser, and prints `1 m = 3.2808399 ft` on the length tab.

One caveat: it deliberately uses the everyday avoirdupois ounce, so it will confirm `120 oz = 3.40194 kg` and say nothing about `oz t`. Keep the unit token in your data. No converter can guess which ounce a supplier meant.

## Three pits I fell into

**1. `parseFloat` drops the suffix without complaining.** In Node 22.22.3, `parseFloat("120 oz t")` returns `120` and exits 0. No warning, no exception, no log line. If your importer takes free-text weights, check the cleaned string against an allowlist *before* calling a numeric parser.

**2. Pint reads a bare `t` as metric ton.** After defining `oz_t`, I fed the raw CSV string straight in: `u.Quantity("120 oz t").to("g")`. Pint split `oz t` into `ounce * metric_ton` and threw a real mouthful:

```text
pint.errors.DimensionalityError: Cannot convert from 'ounce * metric_ton' ([mass] ** 2) to 'gram' ([mass])
```

The same parser turns `120 fl oz` into `femtoliter * ounce`. Normalize `"oz t"` to `"oz_t"` before handing it to Pint. And never reach for `fl oz` in a mass column; it is volume, and [MDN's parseFloat docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseFloat) will not save you from that one.

**3. Rounded constants and early truncation compound.** Someone on the team used `0.4536` for pounds-to-kilograms and `Math.trunc` for inches-to-centimeters. On 10,000 lb of raw material, `10000 * 0.4536 = 4536 kg` against the exact `4535.9237 kg`, a 76.3 g drift. On one 18-inch chain, `Math.trunc(18 * 2.54)` gives `45` instead of `45.72 cm`, losing 7.2 mm per link. Multiply that by 24 chains and you are short 17.28 cm of silver wire. Keep full float precision through the calculation and round once, at presentation.

## The short version

| Approach | Best for | Watch out for |
| --- | --- | --- |
| Explicit factor dict (Python 3.11.1) | CSV imports, strict allowlists | You maintain the factor table |
| Pint 0.24.4 | Audited pipelines, dimensional checks | Declare `oz_t`; normalize suffixes first |
| [This browser-based tool](https://utilvy.com/en/tools/unit-converter/) | Quick kg/lb/in/cm spot checks | Avoirdupois `oz` only, no troy |

Our invoice mismatch came from one stripped suffix, not from bad arithmetic. Once the importer refused unknown unit tokens, the remaining numbers lined up with the scale on the first pass.

More free browser-based utilities at utilvy.com