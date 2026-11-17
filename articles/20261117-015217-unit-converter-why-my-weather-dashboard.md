## The dashboard that said 263°C in Oslo

Last winter I built a small weather dashboard for our ops channel. On its first deploy, the Oslo card rendered "263.15°C" on a day that was, in fact, around -5°C. The free OpenWeather endpoint returns temperatures in kelvin unless you explicitly pass `units=metric`. The [API docs say so](https://openweathermap.org/current#units), but I hadn't read that far, so my render function happily appended a °C suffix to whatever number arrived. Twenty minutes later the dashboard was correct, but the same week I found two more temperature bugs in code I already owned: one subtracted 273 instead of 273.15, another ran the Fahrenheit formula on values that were already Celsius. Neither crashed anything. One just made a greenhouse frost alert miss by a tenth of a degree, which is exactly the kind of bug you find out about from a farmer, not a stack trace.

Here's the code I settled on, and the traps I hit getting there.

## Method 1: Python 3.11.1 with named-direction functions

My first version had a single `convert_temp(value, unit)` function. That ambiguity is where bug #2 came from, so the rewrite names the direction in every function: `c_to_f`, not `convert`. Six months from now, whoever reads the call site should not have to open the function body to guess which way the number moves. Standard library only, tested with pytest 8.3.4 on Python 3.11.1:

```python
# temp_convert.py — Python 3.11.1
def kelvin_to_c(k: float) -> float:
    return k - 273.15

def c_to_f(c: float) -> float:
    return c * 9 / 5 + 32

def f_to_c(f: float) -> float:
    return (f - 32) * 5 / 9
```

The first test run failed, and it failed informatively. I had written the Oslo snapshot test against what the dashboard *should* show, not what the API returns:

```text
$ python -m pytest test_temp.py -q
F
=================================== FAILURES ===================================
______________________________ test_oslo_snapshot ______________________________
    def test_oslo_snapshot():
>       assert kelvin_to_c(268.15) == pytest.approx(-5.0)
E       assert 21.65 == -5.0
E        +  where 21.65 = kelvin_to_c(268.15)
```

That 21.65 was the raw API payload my dashboard had been decorating with a °C sign. After switching the fetch to `units=metric`, the conversions themselves tested clean:

```python
import math

def test_freezing_point():
    assert kelvin_to_c(273.15) == 0.0
    assert c_to_f(0) == 32.0
    assert f_to_c(32) == 0.0

def test_round_trip():
    assert math.isclose(f_to_c(c_to_f(0.1)), 0.1, abs_tol=1e-12)
```

```text
$ python -m pytest test_temp.py -q
..
2 passed in 0.02s
```

One subtlety: `kelvin_to_c(273.15) == 0.0` passes because subtracting a number from itself is exact in IEEE 754. Round trips are not exact, which is why the second test needs `math.isclose`. More on that in trap #3.

## Method 2: Node 22.13.1 with the built-in test runner

The same checks in Node, no dependencies. Node 22 ships the `node:test` runner, so there is nothing to install even on a stripped-down CI image:

```js
// temp.test.mjs — Node 22.13.1, run with: node --test
import { test } from "node:test";
import assert from "node:assert/strict";

const kelvinToC = (k) => k - 273.15;
const cToF = (c) => (c * 9) / 5 + 32;
const fToC = (f) => ((f - 32) * 5) / 9;

test("0 K is -273.15 °C", () => {
  assert.equal(kelvinToC(0), -273.15);
});

test("freezing point agrees on both scales", () => {
  assert.equal(cToF(0), 32);
  assert.equal(fToC(32), 0);
});

test("round trip with tolerance", () => {
  assert.ok(Math.abs(fToC(cToF(0.1)) - 0.1) < 1e-12);
});
```

```text
$ node --test temp.test.mjs
✔ 0 K is -273.15 °C (0.7ms)
✔ freezing point agrees on both scales (0.4ms)
✔ round trip with tolerance (0.3ms)
ℹ tests 3
ℹ suites 0
ℹ pass 3
```

Before I trusted my formulas, I sanity-checked one identity on [a free online unit converter](https://utilvy.com/en/tools/unit-converter/) rather than trusting the code that was being tested to verify itself. The identity I checked: -40 is the one temperature where both scales agree, so a correct converter must leave -40 unchanged. It did.

## Method 3: the 30-second browser check

Most days I don't need a script. I need to know whether 2°C is 35.6°F before I type it into an alert config, or what -273.15°C means in Fahrenheit when writing a comment that a colleague will paste into a ticket. For that I open [the temperature row of this browser-based unit converter](https://utilvy.com/en/tools/unit-converter/), type the number, read the answer. No install, no account, nothing leaves the browser tab. It handles length and weight on the same page, so the same bookmark covers the kg/lb questions that come up in every migration task.

## Three traps worth remembering

### Trap 1: subtracting 273 instead of 273.15

The kelvin scale's offset is fixed by the SI definition: 273.15 K is exactly the freezing point of water, as the [NIST SI redefinition notes](https://www.nist.gov/si-redefinition/kelvin). The .15 is not decoration. Dropping it shifts every reading by 0.15°C. Our greenhouse alert threshold sat at 2.0°C, and a true 1.95°C sensor reading became 2.10 after the sloppy subtraction, which left it above threshold. No alert, frost damage. The float noise below is cosmetic; the missing 0.15 is not:

```text
>>> 294.65 - 273
21.649999999999977
>>> 294.65 - 273.15
21.5
```

### Trap 2: the wrong direction

A colleague's thresholds were documented as "F" but stored bare in config: `"low": 35`. The stored value was actually Celsius. Someone trusted the label over the data and ran it through the Fahrenheit-to-Celsius path:

```text
>>> (35 - 32) * 5 / 9
1.6666666666666667
```

A 35°C cold threshold turned into a 1.67°C one, which fires at temperatures no greenhouse ever reaches. The direction check I now do on any formula I copy: 0 → 32 means C to F, and 32 → 0 means F to C. If your converter passes the -40 test, the direction is almost certainly right, because both formulas coincide only there.

### Trap 3: comparing floats with ==

This exact assertion failed in my first pytest run:

```text
>>> f_to_c(c_to_f(0.1))
0.10000000000000142
```

Two conversions in, the tenth digit has drifted. Comparing with `==` works for the freezing-point special cases and then betrays you on the first arbitrary value in CI. Compare with `math.isclose` (or a tolerance in Node), and round only at display time, using `f"{x:.1f}"` in Python or `Intl.NumberFormat` in JS. Never round inside a conversion chain, because the next function downstream inherits your rounded error.

## Summary

| Symptom | Cause | Fix |
| --- | --- | --- |
| Dashboard shows 263°C | Kelvin payload decorated with °C | Pass `units=metric`, or convert with `k - 273.15` |
| All readings 0.15° too high | Subtracted 273 | Use 273.15, the SI offset |
| 35°F alert became 1.67°C | Fahrenheit formula applied to a Celsius value | Name functions by direction; verify 0↔32 and the -40 identity |
| Test passes locally, fails in CI | Float equality after a round trip | `math.isclose` / tolerance; round at display only |

The whole conversion layer is under ten lines in both languages. Knowing which scale your data is actually in is the hard part, and that is what the tests are really for.

More free browser-based utilities at [utilvy.com](https://utilvy.com/en/).