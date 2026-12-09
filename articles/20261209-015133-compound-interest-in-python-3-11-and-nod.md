# Compound Interest in Python 3.11 and Node 22: Why My Savings Number Was $106 Off

I was building a small savings projection for a side project last month. Ten grand, six percent, five years. I typed the numbers into my own Python script and got $13,382.26. Then I checked the same figures on my bank's savings calculator and it told me $13,488.50.

A hundred and six dollars. I sat there for a good minute wondering who was wrong.

Neither of us was, exactly. I had compounded once a year. The bank compounded every month. That one detail — how often interest gets folded back in — moved the final number by more than a hundred bucks on a plain-looking example. It is the kind of thing that slips past you until a real number disagrees with your code.

Here is how I worked it out, the three ways I ended up using, and the traps that cost me an afternoon.

## The formula, and what each piece actually does

The standard compound interest formula is A = P(1 + r/n)^(nt). P is your starting amount, r the yearly rate as a decimal, n how many times per year interest is added, t the number of years.

I always mess this up by feeding r as `6` instead of `0.06`. So let me be very explicit: `r = 0.06`. Do that and the rest behaves.

## Method 1: Python 3.11 with Decimal

My first fix was a plain function in Python 3.11.2. I used `Decimal` instead of floats because money should not inherit binary rounding errors.

```python
from decimal import Decimal, ROUND_HALF_UP

def future_value(principal, annual_rate, years, times_per_year):
    p = Decimal(str(principal))
    r = Decimal(str(annual_rate))
    n = Decimal(times_per_year)
    growth = (Decimal(1) + r / n) ** (n * years)
    return (p * growth).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

for label, n in [("annually", 1), ("quarterly", 4), ("monthly", 12)]:
    print(f"{label:10} ${future_value(10000, 0.06, 5, n):,}")
```

Run that and you get:

```text
annually   $13,382.26
quarterly  $13,468.55
monthly    $13,488.50
```

There is my missing money. Monthly compounding lands at $13,488.50, which matches the bank. The `str()` wrapping before `Decimal()` is not decoration — passing a float straight in carries its imprecision with it, a point the [Python decimal docs](https://docs.python.org/3/library/decimal.html) spell out with the classic `0.1` example.

## Method 2: Node 22 with Math.pow

In the browser-facing part of the project I needed the same number in JavaScript. Here is the Node 22.13.0 version:

```javascript
function futureValue(principal, annualRate, years, timesPerYear) {
  const growth = Math.pow(1 + annualRate / timesPerYear, timesPerYear * years);
  return principal * growth;
}

const raw = futureValue(10000, 0.06, 5, 12);
console.log(raw);            // 13488.501525493075
console.log(raw.toFixed(2)); // "13488.50"
```

Note the return type on that last line. `toFixed()` hands back a string, not a number. I learned that the hard way when I tried to add to the result and got `13488.50100` instead of `13588.50`. MDN has a [short page on it](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed) that is worth two minutes of your time.

## Method 3: just use an online calculator

After the third time re-deriving this by hand, I stopped. For one-off numbers I now use a [free online compound interest calculator](https://utilvy.com/en/tools/compound-interest-calculator/) to sanity-check my code before I trust it. I paste in the same $10,000 / 6% / 5 years and flip between yearly and monthly compounding. When the calculator agrees with my function to the cent, I move on. When it does not, I know exactly where to look.

That cross-check has caught two bugs for me already this quarter. It is faster than opening a REPL and less error-prone than doing it in my head.

If you would rather skip the browser tab entirely, [this browser-based tool](https://utilvy.com/en/tools/compound-interest-calculator/) runs everything locally — no signup, no upload, nothing sent to a server. That mattered to me because the projection had salary figures in it and I did not want them leaving the machine.

## Three traps that actually bit me

**1. Rounding every month instead of at the end.** I once rounded the running balance inside the loop to two decimals each period. Result: $13,488.47. The correct figure is $13,488.50. Three cents, gone, purely from rounding twelve times a year instead of once. Round at the very end.

**2. Passing the percent as a whole number.** Feed `6` instead of `0.06` into the Node function and you get `367684687169330.2`. It does not throw. It just prints an absurd number and waits for you to notice.

**3. Negative or zero times-per-year.** Setting `n = 0` gives a division by zero, and the expression quietly evaluates to `NaN` in JavaScript. Guard the denominator before you compute.

## Quick comparison

| Method | Result for $10k @ 6% / 5yr monthly | Best for |
| --- | --- | --- |
| Python 3.11 + Decimal | $13,488.50 | Precise backend math |
| Node 22 + Math.pow | 13488.501525493075 → $13,488.50 | Browser and API code |
| Online calculator | $13,488.50 | Fast one-off checks |

The formula did not change across any of these. Only the compounding frequency did, and remembering to convert the rate. Once I nailed those two things my numbers matched everywhere.

More free browser-based utilities at utilvy.com