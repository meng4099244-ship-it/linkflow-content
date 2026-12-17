# Hourly to Salary Calculator: Why My "$30/hr" Offer Wasn't $62,400 a Year (Python 3.11 & Node 22)

## The offer that looked too good

A recruiter emailed me last spring with "$30 an hour, full time." I did the math on the back of a napkin: 30 times 40 is 1,200 a week, times 52 is $62,400. I almost said yes on the spot. It felt clean, round, and believable.

Then the contract arrived. It said 37.5 billable hours, two weeks unpaid, paid quarterly. The same rate suddenly worked out to 30 × 37.5 × 50 = $56,250. Six grand lower, and I hadn't done anything wrong arithmetically. I'd just assumed a year has 52 working weeks and a week has 40 hours.

I've since learned that those two numbers do more damage than any typo. An hourly-to-salary conversion is only as honest as the hours and weeks you feed it. Everything downstream is just multiplication.

Here's how I handle it now, in code and out.

## Method 1: A Python function I actually keep around (Python 3.11.1)

The textbook formula is hourly × hours/week × weeks/year. For a US full-time job people usually mean 40 × 52 = 2,080 hours. I keep a tiny function for it:

```python
# hourly_to_salary.py  -  Python 3.11.1
def annual(hourly: float, hours_per_week: float = 40, weeks: int = 52) -> float:
    return hourly * hours_per_week * weeks

print(annual(30))                 # 62400.0
print(annual(30, 37.5, 50))       # 56250.0
```

Clean. But note the defaults: 40 and 52 are guesses baked into the signature. I pass them explicitly every single time now, because silent defaults are exactly how that $6,150 gap sneaks in. A function that assumes is a function that lies quietly.

From there it's easy to get the other figures. Divide the annual by 12 for a monthly estimate, or by 26 for a twice-monthly paycheck:

```python
year = annual(30, 37.5, 50)
print(year / 12)    # 4687.5   per month
print(year / 26)    # 2163.4615384615383   per paycheck
```

Going the other direction — salary to hourly — is where the real arguments start. The US Office of Personnel Management uses 2,087 hours, not 2,080, because 365.25 ÷ 7 is roughly 52.18 weeks, not a clean 52. That seven-hour difference moves the number:

```python
salary = 62000
print(salary / 2080)   # 29.807692307692307
print(salary / 2087)   # 29.707714422616196
```

The OPM explains the 2,087 divisor in its [official fact sheet](https://www.opm.gov/policy-data-oversight/pay-leave/pay-administration/fact-sheets/computing-hourly-rates-of-pay-using-the-2087-hour-divisor/). When a contract cites "2,087 hours," it's quoting the government, not a typo. I've seen a hiring manager insist the extra seven hours were an error. They weren't.

## Method 2: The same thing in Node, no Python required (Node 22)

On a freelance gig I couldn't assume Python was installed, so I rewrote it in JavaScript. This version reads the inputs from the environment and prints the result as a fixed-decimal string:

```javascript
// salary.mjs  -  Node 22.22.3
const rate = Number(process.env.RATE ?? 30);
const hours = Number(process.env.HOURS ?? 40);
const weeks = Number(process.env.WEEKS ?? 52);
const pay = rate * hours * weeks;
console.log(pay.toFixed(2));            // 62400.00
```

Environment variables are handy here because I can run the same file for every offer: `RATE=30 HOURS=37.5 WEEKS=50 node salary.mjs`. No editing source, no history of half-changed constants.

There's a gotcha hiding in that snippet: the `Number(...)` calls. Drop them and the arithmetic quietly turns into string concatenation. I'll come back to that in the pitfalls.

## Method 3: Check it in the browser before you sign

For a quick sanity check I don't open a terminal at all. I paste the rate into [a free hourly-to-salary calculator](https://utilvy.com/en/tools/hourly-to-salary/) and get weekly, monthly and annual figures side by side. No install, no spreadsheet, nothing to break between calls.

What I like about [this browser-based pay converter](https://utilvy.com/en/tools/hourly-to-salary/) is that it shows the hours and weeks it's actually using. That's precisely the information my napkin math threw away. I can change 52 to 50 and watch the annual number drop in real time, which makes the assumption impossible to ignore.

Two minutes with [an online hourly-to-salary tool](https://utilvy.com/en/tools/hourly-to-salary/) would have saved me the awkward "actually, let me re-read the contract" email. I now run every offer through it during the call, before I say a number out loud. Once you've said a figure, walking it back costs more than the five minutes of checking.

## Three pitfalls that cost me real money

**1. Rounding twice.** Python's `round()` uses banker's rounding, so `round(2.675, 2)` gives `2.67`, not `2.68`. I once rounded an hourly rate to cents and only then multiplied it out; the annual total was off by $40 over a full contract. Round once, at the very end, on the final amount.

```python
>>> round(2.675, 2)
2.67
```

**2. Strings pretending to be numbers.** Form inputs and environment variables arrive as strings. In Node, calling a Number method on one gives:

```
TypeError: rate.toFixed is not a function
    at [eval]:1:39
```

Cast with `Number(rate)` first. The [MDN page on toFixed](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed) confirms the method only exists on Number values, and returns a string once called.

**3. Raw float tails in a contract.** Multiplication doesn't always land clean, and a contract is the last place you want a number that looks like a rounding bug:

```
>>> 27.63 * 2088
57691.439999999995
```

Format for display with something like `f"${pay:,.2f}"`, and never paste the raw float into a PDF. I learned that one after a client asked why their salary had "ninety-nine quadrillionths" of a dollar attached to it.

## Quick comparison

| Method | Best for | Watch out for |
|---|---|---|
| Python function | Scripts, repeat math | Baked-in 40/52 defaults |
| Node snippet | Freelance gigs, no Python | String inputs |
| Browser tool | Quick checks before signing | Confirm the hours and weeks |

The math itself is trivial — a multiply and a divide. Deciding what a "year" and a "week" mean for your particular contract is the part that actually pays. Get those two inputs right and any of these methods will give you the same, correct answer.

More free browser-based utilities at [utilvy.com](https://utilvy.com/)