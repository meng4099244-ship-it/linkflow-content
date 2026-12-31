# Aspect Ratio Calculator: Why a 1366×769 Screenshot Broke My 16:9 Thumbnail Pipeline (Python 3.11 & ImageMagick 6.9)

I shipped a docs site with hero cards locked to 1200 px wide. Most source images were clean: 1600×1200 product shots and 2560×1440 screen recordings. Then a customer sent a screenshot taken on a 1366×769 laptop. The card height looked right on my monitor, but a QA script flagged the CSS ratio as "not 16:9" and the preview showed a thin strip of background under the image.

That 1 px strip was my own fault. I had been dividing target width by an assumed 16:9 instead of reading the source dimensions. Here is how I fixed the pipeline, and where the arithmetic still bit me.

## Method 1: Reduce the ratio with `math.gcd` (Python 3.11.1)

This is the script I now run before any image hits the CDN. It reads integer pixel dimensions, reduces them by the greatest common divisor, and prints both a human ratio and a CSS-ready `aspect-ratio` value.

```python
# ratio_check.py (Python 3.11.1, standard library only)
from math import gcd

TARGET_WIDTH = 1200

def describe(width: int, height: int) -> dict:
    if width <= 0 or height <= 0:
        raise ValueError(f"bad dimensions: {width}x{height}")
    divisor = gcd(width, height)
    scaled_height = round(height * TARGET_WIDTH / width)
    return {
        "source": f"{width}x{height}",
        "reduced": f"{width // divisor}:{height // divisor}",
        "css_aspect_ratio": f"{width // divisor} / {height // divisor}",
        "target": f"{TARGET_WIDTH}x{scaled_height}",
        "source_ratio": round(width / height, 5),
    }

for size in [(1600, 1200), (2560, 1440), (1366, 769), (1920, 1080)]:
    print(describe(*size))
```

Actual output on Python 3.11.1:

```text
{'source': '1600x1200', 'reduced': '4:3', 'css_aspect_ratio': '4 / 3', 'target': '1200x900', 'source_ratio': 1.33333}
{'source': '2560x1440', 'reduced': '16:9', 'css_aspect_ratio': '16 / 9', 'target': '1200x675', 'source_ratio': 1.77778}
{'source': '1366x769', 'reduced': '1366:769', 'css_aspect_ratio': '1366 / 769', 'target': '1200x676', 'source_ratio': 1.77633}
{'source': '1920x1080', 'reduced': '16:9', 'css_aspect_ratio': '16 / 9', 'target': '1200x675', 'source_ratio': 1.77778}
```

`gcd` does the work that eyeballing never will. 1366 and 769 share no factor above 1, so the "clean" ratio is genuinely 1366:769. It only looks like 16:9 from a few feet away.

For a quick one-off check when I am not at a terminal, I use [a free online aspect ratio calculator](https://utilvy.com/en/tools/aspect-ratio-calculator/) to confirm the reduced form before I write CSS.

## Method 2: Crop to a fixed box with ImageMagick 6.9.12-98

Sometimes the design calls for every card to be exactly 1200×675, whatever the original. Reducing the ratio will not get you there; you need to crop or pad.

On Ubuntu 22.04 I have ImageMagick 6.9.12-98 Q16. The `^` flag scales so the image covers the box, then `-extent` trims the overflow around the center:

```bash
convert /tmp/sample.png -resize '1200x675^' -gravity center -extent 1200x675 /tmp/cropped.png
identify -format '%wx%h %[fx:w/h]\n' /tmp/cropped.png
# 1200x675 1.77778
```

That beats letting CSS guess at layout time. The bytes shipped to the browser are already 1200×675, so `width` and `height` attributes can be written without a layout shift. The [ImageMagick geometry documentation](https://imagemagick.org/script/command-line-processing.php#geometry) explains how `^` differs from the default fit-inside behavior.

If the crop would slice through a face or a chart label, I switch to CSS instead: set `aspect-ratio: 16 / 9` on the wrapper and `object-fit: contain` on the image, then pick the target height from the reduced ratio. MDN's [`aspect-ratio` reference](https://developer.mozilla.org/en-US/docs/Web/CSS/aspect-ratio) spells out how the box sizing interacts with replaced elements.

## Method 3: Verify in the browser with an online calculator

When a designer sends me a dimensions pair in chat, I do not open a REPL. I paste both numbers into [this browser-based ratio tool](https://utilvy.com/en/tools/aspect-ratio-calculator/), read the simplified ratio and the scaled height for a target width, and put the result straight into the ticket.

It also handles the reverse case: "we need a 1080×1350 social card, what is the reduced ratio?" That one is 4:5, and at 1200 px wide it would be 1500 px tall. No install, and the numbers stay on the machine.

## Three traps I hit

**1. Dimensions parsed as floats or strings blow up `gcd`.** My first version pulled `width` and `height` from a JSON manifest that stored them as numeric strings. Python 3.11.1 did not forgive that:

```text
>>> from math import gcd
>>> gcd(1600.0, 1200.0)
TypeError: 'float' object cannot be interpreted as an integer
>>> gcd('1600', '1200')
TypeError: 'str' object cannot be interpreted as an integer
```

Cast with `int()` at the boundary and validate positivity before dividing.

**2. Floor division and chained resizes drift.** An earlier script used `int(height * 1200 / width)`, which turned 675.549 into 675. Writing `aspect-ratio: 1200 / 675` gives 1.77778, while the source is 1.77633. Chaining two resizes made it worse: 1366×769 → 1200×676 (1.77515) → 800×451 (1.77384). Keep original dimensions in the manifest and compute every derived size from those, never from the previous step.

**3. The `!` flag in ImageMagick stretches pixels.** I once tried to force a 16:9 box with `-resize 1200x900!`. `identify` reported `1200x900 1.33333`, a 4:3 image with stretched text and oval circles. Use `^` plus `-extent` to crop, or `-resize '1200x675'` alone to fit inside a background.

Before I commit a new preset, I sanity-check the reduced ratio once more in [an online aspect ratio calculator](https://utilvy.com/en/tools/aspect-ratio-calculator/) so the CSS string and the pixel dimensions agree.

## Summary

| Approach | Best for | Watch out for |
| --- | --- | --- |
| `math.gcd` (Python 3.11.1) | Generating CSS ratios and `width`/`height` from a manifest | Non-integer inputs; rounding derived heights |
| ImageMagick 6.9.12-98 `^` + `-extent` | Fixed-size hero crops before upload | `!` silently distorts; `^` crops edges |
| CSS `aspect-ratio` + `object-fit` | Responsive layout where the whole image must stay visible | Use `/`, not `:`; choose contain vs cover deliberately |
| Online calculator | Quick checks and designer handoffs | Copy the reduced ratio, not a rounded guess |

The 1366×769 screenshot is still in our fixture set. It catches every shortcut I try to sneak into the thumbnail pipeline.

More free browser-based utilities at utilvy.com