Last month our order-tracking app started sending broken receipts. One customer got her shipping notification as three separate SMS messages, each fragment useless on its own. My backend log said the text was 161 characters. The Twilio console said 3 segments. Both numbers were "right", and the gap between them is what this post is about.

I have since added a small character audit to the notification pipeline. Here is what I learned, with working code.

## First, the confusing math

SMS is not Twitter. A single SMS carries **160 characters** only if every character fits the GSM 03.38 7-bit alphabet (the full charset is documented on [Wikipedia's GSM 03.38 page](https://en.wikipedia.org/wiki/GSM_03.38)). The moment one character does not fit, the entire message switches to UCS-2 (UTF-16) encoding, and the per-segment budget drops from 160 to **70 characters**.

Read that again: the emoji does not just cost more. The *whole message* re-encodes. Concatenated messages get worse, because multi-part GSM-7 allows 153 chars per segment while multi-part UCS-2 allows only 67.

## Method 1: a Python 3.11.1 segmentation script

This now lives in our repo (Python 3.11.1, standard library only):

```python
GSM7_BASIC = set("@£$¥èéùìòÇ\nØø\rÅåΔ_ΦΓΛΩΠΨΣΘΞÆæßÉ !\"#¤%&'()*+,-./0123456789"
                 ":;<=>?¡ABCDEFGHIJKLMNOPQRSTUVWXYZÄÖÑÜ§¿"
                 "abcdefghijklmnopqrstuvwxyzäöñüà")
GSM7_EXT = set("^{}\\[~]|€")  # extension table: each of these costs 2 units

def is_gsm7(text):
    return all(c in GSM7_BASIC or c in GSM7_EXT for c in text)

def units(text):
    return sum(2 if c in GSM7_EXT else 1 for c in text)

def segment(text):
    if is_gsm7(text):
        u = units(text)
        limit = 160 if u <= 160 else 153
        return ("GSM-7", u, limit, -(-u // limit))
    u = len(text.encode("utf-16-be")) // 2   # UTF-16 code units
    limit = 70 if u <= 70 else 67
    return ("UCS-2", u, limit, -(-u // limit))
```

The message that triggered the ticket was a 160-character shipping notification. Appending one 📦 (we were A/B testing emoji in the status line that week) did this:

```text
msg is exactly 160 chars: 160
segment(msg) -> ('GSM-7', 160, 160, 1)
len(msg + emoji) = 161
segment(em) -> ('UCS-2', 162, 67, 3)
```

`len()` said 161. The carrier counted 162 UTF-16 units across 3 segments. One emoji, triple the cost. That matched the billing line I was staring at.

## Method 2: Node.js 22.13.1 for the X / Twitter-style limits

The same trap exists on social platforms, just with different numbers. X counts a 280 **UTF-16 code unit** budget, not code points. In Node 22.13.1:

```javascript
const tweet = "Rocket launch confirmed 🚀🚀🚀 see you at the pad".repeat(10);
console.log(tweet.length);             // 490  <- UTF-16 units, what the platform checks
console.log([...tweet].length);        // 460  <- code points
console.log(Array.from(tweet).length); // 460
```

Thirty units of difference on the same string. If your pre-submit check uses `[...text].length`, a post can pass your check and still get clipped by the platform. The [MDN Array.from() reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from) covers this code-point view if you need the details.

Slicing by units has its own failure mode: it can cut a surrogate pair in half.

```javascript
const s = "🎉".repeat(10);
const cut = s.slice(0, 15);
console.log(cut.length);              // 15
console.log(JSON.stringify(cut[14])); // "\ud83c"  <- a lone high surrogate
console.log(cut.slice(-2));           // displays as ��
```

That lone surrogate is the stray `�` I kept seeing at the end of truncated push previews. Slice by code points with `Array.from(s).slice(0, 8)` (8 code points, 16 units) and track the unit budget separately.

## Method 3: the zero-setup check

Most days I don't need a script at all. When I'm drafting an SMS template or trimming a tweet, I paste the text into [a free online word counter](https://utilvy.com/en/tools/word-counter/) and read the totals off the page. It runs entirely in the browser, so a draft notification never leaves my machine. That matters when the text contains real order numbers.

[This browser-based tool](https://utilvy.com/en/tools/word-counter/) also counts sentences and estimates reading time, which I reach for when a template grows into something closer to an email. For SMS work, the total character count is the number I watch while trimming wording, and it updates as I type.

Once the draft looks right, [the word counter at utilvy.com](https://utilvy.com/en/tools/word-counter/) is my fast second opinion before anything goes to the gateway. Ten seconds of pasting beats a billing surprise.

## Three pitfalls I hit

**1. GSM-7 extension characters cost double.** The characters `^ { } \ [ ~ ] | €` live on the extension table and each occupies 2 units. One of my test messages ended with a Windows-style path separator:

```text
len(msg) = 97
encoding=GSM-7 units=98 limit=160 segments=1
```

Ninety-seven characters, ninety-eight units. Harmless here, but at 159 characters that single backslash pushes you into a second segment.

**2. `len()` and platform counters use different units.** Python counts code points; carriers and X count UTF-16 units. Every astral emoji (anything beyond U+FFFF) is 1 code point but 2 units. My counter and the platform preview disagreed by exactly the number of emoji in the text, which made the bug look random.

**3. Even UTF-16 is not universal.** Some surfaces count grapheme clusters instead. On Node 22.13.1, the family emoji 👨‍👩‍👧 measures three different ways:

```text
grapheme len: 5 | code points: 8 | utf16 units: 8 | Intl.Segmenter: 1
```

One grapheme, five code points, eight UTF-16 units. If the platform counts graphemes and you count units, the counters disagree again, this time in the opposite direction. [Intl.Segmenter on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter) is the practical reference for the grapheme view.

## Summary

| Check | What to count | Segment / limit math |
| --- | --- | --- |
| Pure GSM-7 SMS | units (extension chars = 2) | 160, then 153 per extra segment |
| Any emoji or accented char | UTF-16 units | whole message becomes UCS-2: 70, then 67 |
| X / Twitter | UTF-16 units | 280 hard cap, emoji = 2 |
| Human-visible text | graphemes | Intl.Segmenter (Node 22+) |

The production fix took ten lines: measure UTF-16 units, decide GSM-7 vs UCS-2, compute segments before sending, and log the segment count next to the message id. The ticket about "messages arriving in threes" has not come back since.

More free browser-based utilities at [utilvy.com](https://utilvy.com).