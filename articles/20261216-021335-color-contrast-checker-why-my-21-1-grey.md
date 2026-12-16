# Color Contrast Checker: Why My "21:1" Grey Label Failed WCAG AA Anyway (Python 3.11 & Node 22)

I shipped a dark-mode toggle for a client dashboard in March. Two days before launch their accessibility auditor sent back one line: "muted labels fail color contrast." That confused me. My own little script had scored those same labels at 21:1, and I was certain they passed.

They didn't. The labels used `color: rgba(0, 0, 0, 0.46)` on a white card. My script read only the RGB part and called it `#000000`. Pure black on white is 21:1, mathematically true but completely irrelevant once the browser blends 46% black over white.

The card background was `#FFFFFF` and the text was 16px regular, so the 4.5:1 rule applied. I had copied the rgba value from the design file and kept only the RGB digits, trusting them while ignoring the 0.46. When I opened the auditor's screenshot, the labels genuinely looked washed out. I had simply never measured what the browser was painting.

That bug cost me a rebuild and a delayed release. Here is how I check contrast now, plus the three mistakes I keep finding in other people's code.

## Method 1: compute it yourself in Python 3.11

I keep a small script around because it runs anywhere with no dependencies. My first version looked reasonable and was wrong:

```python
# Python 3.11.1 - my original, broken checker
def luminance(hex_color):
    r, g, b = (int(hex_color[i:i+2], 16) / 255 for i in (0, 2, 4))
    return 0.2126*r + 0.7152*g + 0.0722*b  # two bugs live here

def contrast(a, b):
    la, lb = luminance(a), luminance(b)
    hi, lo = max(la, lb), min(la, lb)
    return (hi + 0.05) / (lo + 0.05)

print(f"{contrast('#000000', '#FFFFFF'):.2f}:1")
```

Output:

```
21.00:1
```

Two things are broken. I threw away the alpha channel, and WCAG wants *linear* RGB while `int(...)/255` gives gamma-encoded sRGB. Skipping that second step quietly wrecks every mid-tone.

Here is the version I actually run now:

```python
# Python 3.11.1 - corrected, WCAG 2.1 relative luminance
def srgb_to_linear(c):
    c = c / 255.0
    return c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4

def hex_to_luminance(h):
    h = h.lstrip('#')
    r, g, b = (srgb_to_linear(int(h[i:i+2], 16)) for i in (0, 2, 4))
    return 0.2126*r + 0.7152*g + 0.0722*b

def composite(fg, bg, alpha):
    f = [int(fg[i:i+2], 16) for i in (1, 3, 5)]
    b = [int(bg[i:i+2], 16) for i in (1, 3, 5)]
    return '#' + ''.join(f'{round(fc*alpha + bc*(1-alpha)):02X}'
                         for fc, bc in zip(f, b))

def contrast(fg, bg, alpha=1.0):
    fg = composite(fg, bg, alpha)
    la, lb = hex_to_luminance(fg), hex_to_luminance(bg)
    hi, lo = max(la, lb), min(la, lb)
    return (hi + 0.05) / (lo + 0.05)

print(f"{contrast('#000000', '#FFFFFF', 0.46):.2f}:1")
```

The same label now scores:

```
3.45:1
```

The 0.46 alpha blends to `#8A8A8A`, a genuine AA failure for normal text. The formula comes straight from the [W3C relative luminance definition](https://www.w3.org/TR/WCAG21/#dfn-relative-luminance).

## Method 2: let axe-core catch it in the browser

For the client project I moved this into CI. axe-core already handles alpha, gamma, font size and font weight, so I stopped maintaining my own math.

```js
// Node 22.13.1, with @axe-core/playwright
const { chromium } = require('playwright');
const AxeBuilder = require('@axe-core/playwright').default;

(async () => {
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('http://localhost:3000/dashboard');
  const results = await new AxeBuilder({ page })
    .withTags(['wcag2aa']).analyze();
  console.log(results.violations
    .filter(v => v.id === 'color-contrast')
    .map(v => v.nodes[0].failureSummary));
  await browser.close();
})();
```

One violation came back with a message I could paste straight into a ticket:

```
Element has insufficient color contrast of 3.45
(foreground color: #8a8a8a, background color: #ffffff,
font size: 12.0pt (16px), font weight: normal).
Expected contrast ratio of 4.5:1
```

That detail is why axe stays in the pipeline. It names the element and the threshold together, so a designer can see the blended colour and the required ratio in one line. I stopped arguing about whether a grey "looked readable" after that. The report either hits 4.5:1 or it doesn't.

One caveat: axe checks rendered text, so it needs a running page. My Python script still wins when I am reviewing a palette before a single component exists.

## Method 3: eyeball it with an online tool

Sometimes I only have two hex values and no running app. For a quick check I reach for a [free online contrast checker](https://utilvy.com/en/tools/color-contrast-checker/): paste the foreground and background, and it reports AA and AAA for normal and large text.

This [browser-based WCAG tool](https://utilvy.com/en/tools/color-contrast-checker/) also shows a live preview, which matters when a colour "looks fine" but isn't. [The colour contrast checker on Utilvy](https://utilvy.com/en/tools/color-contrast-checker/) put the exact number in front of me in about two seconds, with no install and no npm.

It caught a `#777777` case for me last week: visually fine, but 4.48:1 against white, just under the 4.5:1 line.

## Three traps that keep biting people

**1. Forgetting alpha compositing.** `rgba(0, 0, 0, 0.46)` is not black. Blended over white it becomes `#8A8A8A` at 3.45:1. Feed the raw `#000000` into a formula and you get a meaningless 21:1. Blend first, then measure.

**2. Skipping gamma linearization.** Take `#767676` on white. With correct sRGB-to-linear conversion it lands at 4.54:1 and passes AA for normal text. Divide by 255 and skip the curve, and you will calculate 2.05:1, then "fix" a colour that was already fine. I have watched two teammates do exactly that.

**3. Mixing up large and normal text thresholds.** Pure red `#FF0000` on white is 4.00:1. That passes AA for large text (18pt, or 14pt bold) at 3:1, and fails for body text at 4.5:1. Same pair, opposite verdict. I once shipped a red error label at 4.00:1 and thought I was clear, until QA pointed out it was 13px. MDN breaks down the [WCAG contrast requirements](https://developer.mozilla.org/en-US/docs/Web/Accessibility/Understanding_WCAG/Perceivable/Contrast) if you want the exact cutoffs.

## Quick reference

| Check | Tool | Result for my label |
| --- | --- | --- |
| Naive hex-only math | Python (buggy) | 21.00:1, false pass |
| Alpha + gamma corrected | Python 3.11 | 3.45:1, AA fail |
| Automated audit | axe-core in CI | flags 3.45:1, needs 4.5:1 |
| Manual spot check | online contrast checker | 3.45:1 + live preview |

My rule now: blend, linearize, then judge against the right text size. Do those three in order and the numbers stop lying.

More free browser-based utilities at utilvy.com