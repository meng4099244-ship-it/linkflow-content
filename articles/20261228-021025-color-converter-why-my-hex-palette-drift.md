Last month I moved a five-color brand palette out of a legacy stylesheet and into a token generator. The job sounded dull: read HEX, shift to HSL, drop lightness by 4% for hover states, write HEX back.

Then our designer opened the PR and flagged four of the five hover swatches. They were off by one or two channel values. `#2B6CB0` came out `#2761A0` where Figma said `#2762A0`. Not dramatic, but on a button sitting next to the original it looks like someone picked a different blue.

The bug was not in the color math. It was in how I rounded the intermediate HSL numbers. Here is the fix, plus the two scripts I now run before committing tokens.

## Method 1: Python 3.11.1 with the standard library

`colorsys` does the conversion with no third-party packages. The rule I broke: keep `h`, `l`, and `s` as floats all the way through, and round only at the very end when RGB becomes HEX.

```python
# Python 3.11.1 — stdlib only
import colorsys
def shade(v, dl=0.0):
    s = v.strip().lstrip('#')
    if len(s) in (3,4): s = ''.join(c*2 for c in s)
    if len(s) not in (6,8): raise ValueError(f'bad HEX: {v!r}')
    h,l,sat = colorsys.rgb_to_hls(*(int(('#'+s)[i:i+2],16)/255 for i in (1,3,5)))  # HLS, not HSV
    out = colorsys.hls_to_rgb(h, max(0,min(1,l+dl)), sat)
    return '#' + ''.join(f'{round(max(0,min(1,x))*255):02X}' for x in out), (h*360,sat*100,l*100)
for c in ['#2B6CB0','#0F766E','#B83280','#F6AD55','#4C51BF']:
    o,(h,s,l) = shade(c)
    print(f'{c} -> hsl({h:.1f}, {s:.1f}%, {l:.1f}%) -> {o}')
```

With zero lightness change, every swatch came back byte for byte:

```
#2B6CB0 -> hsl(210.7, 60.7%, 42.9%) -> #2B6CB0
#F6AD55 -> hsl(32.8, 89.9%, 64.9%) -> #F6AD55
#4C51BF -> hsl(237.4, 47.3%, 52.4%) -> #4C51BF
```

That no-op round trip is my smoke test for any conversion code. If a color cannot survive HEX → HSL → HEX untouched, the pipeline is already lossy before you adjust anything. Calling `shade(c, -0.04)` produced `#2762A0`, `#0D645D`, `#A82E75`, `#F5A442`, and `#4146B6`, which matched the Figma hover exports exactly.

## Method 2: Node 22.22.3 without dependencies

Our front-end build runs on Node, so I needed the same math there without adding a package. Hand-writing the HSL-to-RGB step takes a couple dozen lines and keeps full float precision, which matters when one palette feeds both CSS and a canvas component.

```javascript
// Node 22.22.3 — no dependencies
const byte = x => Math.round(Math.min(1,Math.max(0,x))*255).toString(16).padStart(2,'0').toUpperCase();
function shade(v, dl = 0) {
  let s = v.trim().replace(/^#/, '');
  if (s.length < 5) s = [...s].map(c => c+c).join('');
  const [r,g,b] = [0,2,4].map(i => parseInt(s.slice(i,i+2),16)/255);
  const mx = Math.max(r,g,b), mn = Math.min(r,g,b), l = (mx+mn)/2, d = mx-mn;
  const sat = d ? d/(1-Math.abs(2*l-1)) : 0;
  let h = d ? (mx===r ? ((g-b)/d)%6 : mx===g ? (b-r)/d+2 : (r-g)/d+4)*60 : 0;
  h = ((h%360)+360)%360;
  const L = Math.min(1,Math.max(0,l+dl)), q = L<.5 ? L*(1+sat) : L+sat-L*sat, p = 2*L-q;
  const f = t => (t<0&&(t+=1), t>1&&(t-=1), t<1/6 ? p+(q-p)*6*t : t<.5 ? q : t<2/3 ? p+(q-p)*(2/3-t)*6 : p);
  return '#' + byte(f(h/360+1/3)) + byte(f(h/360)) + byte(f(h/360-1/3));
}
for (const c of ['#2B6CB0','#0F766E','#B83280','#F6AD55','#4C51BF'])
  console.log(`${c} -> ${shade(c, -0.04)}`);
```

Five outputs, identical to Python byte for byte: `#2762A0`, `#0D645D`, `#A82E75`, `#F5A442`, `#4146B6`. I check that whenever two runtimes write one token file.

## Method 3: Sanity-check a single swatch in the browser

For one-off checks I paste the HEX into [a free online HEX to RGB to HSL converter](https://utilvy.com/en/tools/color-converter/). It shows all three formats with a live preview, so a wrong value catches my eye before it reaches CSS.

For `#2B6CB0` you should see `rgb(43, 108, 176)` and HSL numbers around `211, 61, 43`. One quirk: [this browser-based color converter](https://utilvy.com/en/tools/color-converter/) prints HSL as three bare numbers, so you add the `%` signs yourself in CSS. `hsl(211, 61, 43)` gets dropped by the browser, while `hsl(211, 61%, 43%)` is valid; the [MDN hsl() reference](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/hsl) covers the syntax.

I keep [the color conversion tool](https://utilvy.com/en/tools/color-converter/) open while reviewing a PR. I pasted `#2B6CB0` and `#F6AD55` there during that token migration; both matched my corrected Python output, which settled the argument with design.

## Three traps that cost me an afternoon

**1. Rounding HSL to whole numbers before converting back.** My first version had one extra line:

```python
h, l, s = round(h * 360) / 360, round(l * 100) / 100, round(s * 100) / 100
```

That turned `#2B6CB0` into `#2B6BB1` on a no-op round trip, and `#2762A0` into `#2761A0` for the hover shade. Chaining eight `-0.02` lightness steps drifted all the way to `#1B436F` instead of `#1B4470`. Rounding at the last step only fixes all of it. I turned that no-op round trip into a CI assertion, and it caught the same slip twice.

**2. Parsing shorthand HEX as one integer.** `int('08F', 16)` gives `143`, which formats as `#00008F`, not `#0088FF`. The same mistake turns `#ABCD` into `#00ABCD` instead of `#AABBCCDD`. Doubling each nibble first (`''.join(ch * 2 for ch in s)`) handles 3- and 4-digit HEX correctly. Skip that step and you also get `ValueError: bad HEX: '#08F'` from the length check.

**3. Mixing up HLS and HSV saturation.** `colorsys` gives you `rgb_to_hls`, where `s` is HSL saturation. If you grab `s` from `rgb_to_hsv` instead, `#2B6CB0` (HSL `211, 61%, 43%`) becomes `#1B6CC0`, a much louder blue that nobody approved. The [Python colorsys docs](https://docs.python.org/3.11/library/colorsys.html) list both functions side by side; read the function name before you copy the tuple unpack.

## Which approach I reach for

| Approach | When I use it | Watch out for |
| --- | --- | --- |
| Python 3.11.1 + `colorsys` | Batch token generation, CI checks | Keep floats; `rgb_to_hls` is not `rgb_to_hsv` |
| Node 22.22.3 hand-rolled | Build scripts that already run on Node | Normalize negative hue with `((h % 360) + 360) % 360` |
| Browser converter | Spot-checking one color during review | Add `%` to HSL saturation and lightness in CSS |

The whole mess came from treating HSL as a lossy storage format. It is fine as a workspace for shifting lightness, as long as you round once, at the end, and verify with a no-op round trip.

More free browser-based utilities at utilvy.com