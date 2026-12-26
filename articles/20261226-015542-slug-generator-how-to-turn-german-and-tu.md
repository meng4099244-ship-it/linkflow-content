# Slug Generator: How to Turn German and Turkish Titles into Clean 60-Character URLs (Python 3.11 & Node 22)

Last month I moved 120 German and French docs into a small Eleventy site. My build script turned titles into URLs with a one-liner I had copied from a Stack Overflow answer years ago.

Then Search Console started reporting soft 404s on pages that clearly existed. One of them was `/docs/stra-e-brucke-was-ist-neu-in-v2-4`. The title was "Straße & Brücke: Was ist neu in v2.4?". Somewhere between `.lower()` and `encode("ascii", "ignore")`, the `ß` had vanished and left a stray hyphen behind.

I wanted one rule set that handled accents, ligatures, punctuation, and a 60-character cap the same way on the server and in the editor preview. Here is what I ended up with.

## Method 1: Python 3.11.1, standard library only

`unicodedata.normalize("NFKD")` splits accented letters into a base character plus a combining mark. It does not split `ß`, `ø`, `æ`, or `ł`, so you need a small transliteration map before normalization.

I also use `casefold()` rather than `lower()`. In Python 3.11.1, `"Straße".casefold()` returns `"strasse"`, while `"Straße".lower()` stays `"straße"`. That single difference fixes the bug I hit.

```python
# slug_gen.py — Python 3.11.1, standard library only
import re
import unicodedata

TRANSLIT = str.maketrans({
    "ß": "ss", "ø": "o", "æ": "ae", "œ": "oe",
    "đ": "d", "ł": "l", "þ": "th", "ð": "d",
})

def slugify(title: str, max_len: int = 60) -> str:
    s = title.translate(TRANSLIT).casefold()
    s = unicodedata.normalize("NFKD", s)
    s = s.encode("ascii", "ignore").decode("ascii")
    s = re.sub(r"[^a-z0-9]+", "-", s).strip("-")
    return s[:max_len].rstrip("-") if len(s) > max_len else s

titles = [
    "Über uns: Café & Bäckerei — 50% Rabatt!",
    "Straße & Brücke: Was ist neu in v2.4?",
    "İstanbul'da buluşma: Ø 12, Łódź, Æther",
    "How to Ship a 60-Character Slug Without Trailing Hyphens on Long Release Notes",
]
for t in titles:
    print(slugify(t))
```

Running `python3 slug_gen.py` gives me:

```text
uber-uns-cafe-backerei-50-rabatt
strasse-brucke-was-ist-neu-in-v2-4
istanbul-da-bulusma-12-odz-ther
how-to-ship-a-60-character-slug-without-trailing-hyphens-on
```

`casefold()` also turns the dotted capital `İ` into `i` plus a combining dot, which NFKD and the ASCII pass strip cleanly. That is why `İstanbul` becomes `istanbul` instead of a broken `i-stanbul`.

The stdlib behavior is documented in the Python [unicodedata.normalize](https://docs.python.org/3/library/unicodedata.html) reference. I keep the code dependency-free so the same script runs on the CI image without a wheel cache.

## Method 2: Node 22.22.3 for the editor preview

My editor runs in the browser, so I needed the exact same output in JavaScript. Node 22.22.3 gives me `String.prototype.normalize` and spread iteration over code points, which is enough.

```js
// slug_gen.mjs — Node 22.22.3
const TRANSLIT = { 'ß': 'ss', 'ø': 'o', 'æ': 'ae', 'œ': 'oe',
                   'đ': 'd', 'ł': 'l', 'þ': 'th', 'ð': 'd' };

function slugify(title, maxLen = 60) {
  return [...title]
    .map(ch => TRANSLIT[ch] ?? ch)
    .join('')
    .toLowerCase()
    .normalize('NFKD')
    .replace(/[\u0300-\u036f]/g, '')
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-+|-+$/g, '')
    .slice(0, maxLen)
    .replace(/-+$/, '');
}

console.log(slugify('Straße & Brücke: Was ist neu in v2.4?'));
// strasse-brucke-was-ist-neu-in-v2-4
```

One caveat: JavaScript has no `casefold()`, so `toLowerCase()` leaves `ß` alone. The `TRANSLIT` map has to run first, before lowercasing. MDN's [String.prototype.normalize](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/normalize) page explains the NFKD form if you want the details.

I feed both implementations the same list of awkward titles in a test and diff the output. Zero mismatches so far, which matters when the preview URL has to match the deployed one.

## Method 3: Check the awkward titles in a browser

For the thirty or so one-off titles I edit by hand, I do not want to open a terminal. I paste them into a free online slug generator and compare the result with what my build script produced.

I use [this browser-based slug tool](https://utilvy.com/en/tools/slug-generator/) when a title has mixed scripts or a long tail of punctuation. It shows the hyphen and underscore variants in one click, so I can spot a bad cut before I commit the Markdown file.

It also helps when a colleague sends me a title over chat and asks what the final URL will be. I paste it into the [Slug Generator utility](https://utilvy.com/en/tools/slug-generator/), copy the output, and skip the round trip through a local script.

## Three traps that cost me an afternoon

**1. `.lower()` silently eats `ß`, `ø`, `æ`, and `ł`.** My original line was `unicodedata.normalize("NFKD", title.lower())`. On `"Straße & Brücke: Was ist neu in v2.4?"` it printed:

```text
strae-brucke-was-ist-neu-in-v2-4
```

No exception, no warning. The URL just pointed at a page that would never be generated. `casefold()` plus the transliteration map fixed it.

**2. `\W` in JavaScript is ASCII-only.** `"Café & Bäckerei".toLowerCase().replace(/\W+/g, '-')` returns `"caf-b-ckerei"`. Every accented letter is treated as a separator. I now use `[^a-z0-9]+` after stripping combining marks instead of reaching for `\W`.

**3. Truncating at 60 leaves a hanging hyphen, and non-Latin titles collapse to an empty string.** Slicing the raw cleaned string at 60 characters gives me `"how-to-ship-a-60-character-slug-without-trailing-hyphens-on-"`. The trailing `-` looks minor until your sitemap and RSS feed disagree on the URL. Call `.rstrip("-")` or `.replace(/-+$/, '')` after the slice.

The empty case is worse. `slugify("日本語のタイトル")` returns `""`, so the route becomes `/docs/`. If you store slugs in SQLite with a primary key, two titles that normalize alike will also bite you:

```text
sqlite3.IntegrityError: UNIQUE constraint failed: posts.slug
```

I now append a `-2` or `-3` suffix on collision and reject any empty slug at build time instead of writing a broken route.

## Quick comparison

| Approach | Handles `ß` / `ø` / `ł` | Needs install | Best for |
| --- | --- | --- | --- |
| Python 3.11.1 stdlib + map | Yes, with `TRANSLIT` | No | CI builds, batch migrations |
| Node 22.22.3 + map | Yes, map must run first | No | Editor previews, shared JS |
| [Online slug generator](https://utilvy.com/en/tools/slug-generator/) | Yes, paste and check | No | One-off titles, quick review |

I keep the transliteration table in one file and diff both implementations against the 120 migrated titles on every build. Most slug bugs are silent, so that diff catches more than a unit test written with clean ASCII strings.

More free browser-based utilities at [utilvy.com](https://utilvy.com/)