# HTML Entity Encoder in Python 3.11 and Node 18: Why My Comment Form Showed `&lt;` Instead of `<`

I shipped a comment form last month and spent the better part of an evening staring at a bug that, in hindsight, was almost funny. A user typed `Alice & Bob's <team> said "ship it"` into the box. What rendered on the page was a literal `Alice &amp; Bob&#x27;s &lt;team&gt; said &quot;ship it&quot;`. Every angle bracket had been escaped twice. I had encoded on the way in *and* the templating layer had encoded again on the way out.

That little disaster taught me to be deliberate about where encoding happens. This is the write-up I wish I'd had that night: three ways to encode and decode HTML entities, the exact outputs on the versions I run, and the three traps that cost me the most time.

## The setup: what I was actually trying to do

I had two jobs that kept showing up. First, take raw user text and make it safe to drop into HTML, so `<script>` stays text instead of becoming a tag. Second, take text that had come *back* out of an HTML source — a scraped API response, an exported CMS field — and turn `&amp;` and `&#x27;` into readable characters.

Those are opposite directions. People mix them up constantly, and I did too. Encoding is plain character → entity. Decoding is entity → plain character. Keep that straight and the rest is mechanical.

Let me use one string throughout so the outputs are comparable:

```
Alice & Bob's <team> said "ship it"
```

## Method 1: Python 3.11 with the standard library

`html.escape()` and `html.unescape()` are in the standard library. No install, no dependency. I was running Python 3.11.1 when I captured these.

```python
# Python 3.11.1
import html

raw = "Alice & Bob's <team> said \"ship it\""
safe = html.escape(raw)          # quote=True is the default
print("escaped  :", safe)
print("unescaped:", html.unescape(safe))

# attribute-safe variant: also escapes quotes
print("noquote  :", html.escape(raw, quote=False))
```

Actual output from that run:

```
escaped  : Alice &amp; Bob&#x27;s &lt;team&gt; said &quot;ship it&quot;
unescaped: Alice & Bob's <team> said "ship it"
noquote  : Alice &amp; Bob's &lt;team&gt; said "ship it"
```

Two things worth noticing. The apostrophe became `&#x27;`, not `&apos;`. That is just the CPython behavior. And `quote=False` leaves both quote characters alone, which is fine for a text node and wrong inside a `title="..."` attribute.

For reference, the allowed names are defined in the [WHATWG named character references table](https://html.spec.whatwg.org/multipage/named-characters.html), which is why you get `&quot;` for `"` and a numeric reference for `'`.

## Method 2: Node 18, doing it by hand (and why order matters)

On the Node side I was on v18.19.1. Node has no built-in `escapeHtml`, so for a small script I write a five-line chain. The order is not cosmetic:

```javascript
// Node 18.19.1
function escapeHtml(s) {
  return s
    .replace(/&/g, "&amp;")    // MUST be first
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#x27;");
}

const raw = "Alice & Bob's <team> said \"ship it\"";
console.log(escapeHtml(raw));
```

Output:

```
Alice &amp; Bob&#x27;s &lt;team&gt; said &quot;ship it&quot;
```

Identical to Python, which is a good sanity check. Now flip the first two lines — escape `<` before `&`:

```
Alice &amp; Bob&#x27;s &amp;lt;team&amp;gt; said &quot;ship it&quot;
```

See `&amp;lt;`? The `<` became `&lt;`, then the `&` in that fresh entity got escaped again. That single ordering mistake is the source of a huge fraction of the "double-escaped" bug reports I have seen. Ampersand first. Always.

If you would rather not own that code, the `entities` package on npm is solid and its `decodeHTML` handles the full named-reference set. For decoding in the browser, [MDN's HTML entities reference](https://developer.mozilla.org/en-US/docs/Glossary/Entity) is the page I keep open.

## Method 3: when I just want to check one string

A lot of my real usage is not in code at all. It is a one-off: I paste a field from a CSV, or I want to confirm what `&#x27;` looks like decoded before I write a regex around it. For that I use [a free online HTML entity encoder](https://utilvy.com/en/tools/html-entity-encoder/) that runs entirely in the tab.

No server round trip, so nothing I paste leaves the browser. It handles both directions, which matters because I am usually bouncing between an encoded incoming value and a decoded readable one. There is a live preview, so I can paste a messy API response and read it straight away.

If you are doing the same cleanup I was — checking user-submitted text before it hits a page — [this browser-based HTML entity tool](https://utilvy.com/en/tools/html-entity-encoder/) is faster than spinning up a REPL for a single line. I also keep [the HTML entity encoder page](https://utilvy.com/en/tools/html-entity-encoder/) bookmarked for the numeric references I never remember.

## Three traps that actually bit me

**1. Encoding on both sides.** My original bug. If your template engine already escapes, do not pre-escape the string. `html.escape(html.escape(raw))` produces this, which is exactly what my comment form showed:

```
Alice &amp;amp; Bob&amp;#x27;s &amp;lt;team&amp;gt; said &amp;quot;ship it&amp;quot;
```

**2. Decoding is more forgiving than you expect.** `html.unescape()` accepts references with no trailing semicolon, and it will happily decode them. I fed it a malformed string while cleaning a legacy export:

```
>>> html.unescape('Alice &ampBob &ltteam&gt')
'Alice &Bob <team>'
```

It silently produced `&Bob` and a `<team>` tag. That is convenient for dirty data and dangerous for validation. Do not treat "unescape produced something reasonable" as proof the input was well formed.

**3. The apostrophe is not `&apos;`.** I kept writing `&apos;` in a Python replacement and wondering why tests failed. CPython emits `&#x27;`. If you are comparing strings byte for byte, that mismatch will fail every time, even though both render as an apostrophe.

## Quick comparison

| Need | Python 3.11.1 | Node 18.19.1 | Browser, no install |
| --- | --- | --- | --- |
| Encode text | `html.escape(s)` | five `.replace()` calls, `&` first | paste into the online encoder |
| Decode text | `html.unescape(s)` | `entities.decodeHTML` or reverse replaces | paste into decode mode |
| Quote handling | `quote=True` default | explicit `"` and `'` lines | live preview shows result |
| Lenient malformed input | yes, decodes without `;` | depends on library | depends on implementation |

I still reach for the standard library when the code is going into a repo. I reach for the browser tool when the answer is one line long and I need it ten seconds ago. Both have earned a place in my workflow.

More free browser-based utilities at utilvy.com