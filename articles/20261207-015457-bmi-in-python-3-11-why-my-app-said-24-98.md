# BMI in Python 3.11: Why My App Said 24.98 While the Clinic Chart Said Overweight

Last month a user filed an issue against our little fitness tracker: "Your BMI says I'm fine, my doctor's chart says I'm overweight. One of you is wrong."

The stored profile read 79.5 kg and 178.4 cm. My script printed 24.98, which lands in the Normal weight band. The clinic's chart, based on the same person measured the same week, showed 25.2 and the word "Overweight". No medication change, no dramatic weight swing. Two tools, two categories, one annoyed user.

The cause was embarrassingly simple. Somewhere in the sync pipeline, profile values got rounded to whole numbers before the BMI was recomputed. 79.5 kg became 80, 178.4 cm became 178, and the result jumped from 24.98 to 25.25 — clean across the [WHO cutoff at 25.0](https://www.who.int/news-room/fact-sheets/detail/obesity-and-overweight). One rounding step, one crossed boundary.

Here is what I re-learned that afternoon, plus the three ways I now compute BMI depending on context.

## Method 1: a straight Python script

For anything that runs server-side, I keep a ten-line helper. This is the whole thing, verified on Python 3.11.1:

```python
# bmi.py -- Python 3.11
def bmi_metric(weight_kg: float, height_cm: float) -> float:
    height_m = height_cm / 100
    return weight_kg / height_m ** 2

def who_category(bmi: float) -> str:
    if bmi < 18.5:
        return "Underweight"
    if bmi < 25:
        return "Normal weight"
    if bmi < 30:
        return "Overweight"
    return "Obese"

bmi = bmi_metric(79.5, 178.4)
print(f"{bmi:.2f}")
print(who_category(bmi))
```

Run `python3 bmi.py` and you get:

```
24.98
Normal weight
```

Two details matter. The height has to reach the formula in metres, so `height_cm / 100` happens first. And the exponent applies to the height, which is why the code says `height_m ** 2` and not something looser — more on that below, because I once got it wrong in production.

## Method 2: JavaScript and the 703 factor

The US-facing part of the app receives height in inches and weight in pounds. Converting to metric first works, but the CDC publishes a [703 factor](https://www.cdc.gov/bmi/adult-calculator/bmi-calculator-for-adults.html) for imperial units directly, so I use it and skip the conversion:

```js
// Node 18.19.1
const bmiImperial = (lbs, inches) => 703 * lbs / inches ** 2;

console.log(bmiImperial(175.2, 70.5).toFixed(2)); // "24.78"
```

One JavaScript surprise here: `toFixed(2)` returns a string, not a number. Sorting a list of BMI values by a `toFixed` result sorts them alphabetically and puts 9.4 after 30.1. Convert back with `Number(...)` if you need the value, or keep the raw float and format only at the display layer.

## Method 3: when I need an answer, not code

Most of the time I'm not building a feature. I'm checking whether the number on a lab report matches the number in my head. Writing a throwaway script for that is silly, so I keep [a free online BMI calculator](https://utilvy.com/en/tools/bmi-calculator/) open instead. Paste height and weight, and it gives the BMI, the WHO category, and a healthy weight range for that height in one screen. Because it runs entirely in the browser, nothing gets uploaded — which matters when the numbers belong to someone else.

I also use [this browser-based tool](https://utilvy.com/en/tools/bmi-calculator/) to sanity-check the two code paths above. Feed it 79.5 and 178.4 and it agrees with the Python output to two decimals. When my script and the calculator disagree, my script is the one that's wrong.

One caveat that applies to all three methods: the adult formula isn't valid for anyone under 18. Paediatric BMI uses age-and-sex percentiles, which is a different calculation entirely.

## Three pitfalls that actually bit me

**1. Rounding inputs before computing.** This was the original bug. With real inputs the result is 24.98; with pre-rounded inputs it's a different category:

```
79.5 kg / 178.4 cm  ->  24.979136922117878   (Normal weight)
80 kg   / 178 cm    ->  25.24933720489837    (Overweight)
```

Round only the final display value. Never round anything you plan to divide with.

**2. Mixing unit systems.** An early draft of the sync job accepted pounds as if they were kilograms. The math ran without a single warning:

```
160 / 1.78 ** 2  ->  50.49867440979674
```

A BMI of 50.5 for a 160-pound adult is not a medical emergency, it's a unit bug. Since then the function takes explicit arguments named `weight_kg` and `height_cm`, and anything outside a plausible range gets rejected before the division. When I'm double-checking by hand, the [BMI calculator on utilvy](https://utilvy.com/en/tools/bmi-calculator/) simply flags impossible inputs instead of multiplying my mistake by two hundred.

**3. Operator precedence.** At some point I "simplified" `weight_kg / height_m ** 2` into `weight_kg / height_m * 2`. Both run. Only one is division by a square:

```
79.5 / 1.784 ** 2  ->  24.979136922117878
79.5 / 1.784 * 2   ->  89.12556053811659
```

A BMI of 89 ships silently to production unless a test pins the expected value. Mine didn't. It does now.

## Which approach, when

| Situation | Approach | Watch out for |
| --- | --- | --- |
| Server-side feature | Python 3.11, kg and cm | rounding inputs before dividing |
| Imperial units in JS | the 703 factor | `toFixed()` hands back a string |
| Quick one-off check | an online BMI tool | under-18 needs percentiles, not this formula |

## Wrap-up

BMI is one division. The hard part is everything around it: unit discipline, rounding order, and treating the category boundary as a red flag rather than a diagnosis. The raw gap between 24.98 and 25.25 was the entire bug, and a single print statement would have caught it on day one.

If you want to check your own numbers without writing anything, the BMI calculator I used takes about ten seconds.

More free browser-based utilities at [utilvy.com](https://utilvy.com).