# Number to Words: Why My Contract Reference "0012" Was Read Aloud as "Twelve" (Python 3.11 & Node 22)

Our invoice system generates a reference number for every contract. They look like `0012`, `0042`, `0307`: always four digits, always zero-padded. An accessibility vendor we hired last month reads these references out loud to callers over the phone. The first batch went out and someone immediately called back confused. The IVR said "twelve" for reference `0012`. They were holding contract `0012` and heard "twelve," which didn't match anything on their paperwork.

I reproduced it in about five minutes. Our reference came from the database as a string, but somewhere in the pipeline it got converted to an integer before being turned into words. The conversion ate the leading zeros. By the time the text-to-speech engine saw it, `0012` had become `12`, and no amount of TTS tuning was going to bring those two zeros back.

This is the kind of bug that looks harmless in a diff and embarrassing on a phone call. Here's how I fixed it, plus the two other number-to-words traps that bit me in the same week.

## The mental model: a reference is a label, not a quantity

The core mistake is treating an identifier like a number. A number answers "how many." A reference answers "which one." `0012` and `12` are the same quantity but different labels, and a library that converts numbers to words is built for the first question.

Every library I tried does the same thing when you hand it an integer: the zeros are gone before the function even sees them. Python shows it plainly:

```python
# Python 3.11.1
ref = "0012"
print(int(ref))   # 12  <- the two leading zeros are already gone
```

So the fix isn't a different library. It's deciding what you actually want spoken. For an identifier, you almost always want **digit by digit**: "zero, zero, one, two." For a quantity, you want the cardinal form: "twelve." Mixing them up is the whole bug.

## Method 1: Python 3.11 with num2words, and a digit-by-digit map

For quantities I use `num2words` 0.5.14. Install it with:

```bash
pip install num2words==0.5.14
```

For the plain cardinal value it does what you'd expect:

```python
from num2words import num2words

print(num2words(12))     # twelve
print(num2words(2026))   # two thousand and twenty-six
```

But for our references I needed each digit spoken separately, so I wrote a tiny mapper and never let the value touch `int()`:

```python
# Python 3.11.1
DIGITS = ["zero", "one", "two", "three", "four",
          "five", "six", "seven", "eight", "nine"]

def speak_reference(ref: str, width: int = 4) -> str:
    if not ref.isdigit():
        raise ValueError(f"reference must be digits only, got {ref!r}")
    padded = ref.zfill(width)
    return ", ".join(DIGITS[int(ch)] for ch in padded)

print(speak_reference("12"))    # zero, zero, one, two
print(speak_reference("307"))   # zero, three, zero, seven
print(speak_reference("0012"))  # zero, zero, one, two
```

`zfill(width)` is the important line. It pads on the left and keeps the string a string. The `isdigit()` guard matters too: without it, a value like `A012` would slip through and blow up with a confusing `ValueError` deep in the comprehension instead of a clear message up front.

One thing that surprised me: `num2words` inserts "and" in British style. `num2words(2026)` gave me `two thousand and twenty-six`. If you're feeding a US English TTS voice, that "and" can sound slightly off, though it's harmless. Our vendor used a US voice and didn't complain about it, so I left it alone.

## Method 2: Node 22 with number-to-words

Our API layer is Node, so I needed the same logic there. I used `number-to-words` 1.2.5:

```bash
npm install number-to-words@1.2.5
```

The cardinal conversion is a one-liner:

```javascript
// Node 22.13.1
const { toWords } = require("number-to-words");

console.log(toWords(12));    // twelve
console.log(toWords(2026));  // two thousand, twenty-six
```

Notice the difference from Python: Node gives `two thousand, twenty-six` with a comma and no "and." Both are correct English, but if you compare outputs across services for consistency, they won't match. That's worth knowing before you write a test that asserts an exact string.

For the reference itself, I again avoid converting the whole thing to a number:

```javascript
// Node 22.13.1
const { toWords } = require("number-to-words");

const DIGITS = ["zero", "one", "two", "three", "four",
                "five", "six", "seven", "eight", "nine"];

function speakReference(ref, width = 4) {
  if (!/^\d+$/.test(ref)) throw new Error("reference must be digits only");
  return ref.padStart(width, "0")
            .split("")
            .map(d => toWords(Number(d)))
            .join(", ");
}

console.log(speakReference("12"));   // zero, zero, one, two
console.log(speakReference("307"));  // zero, three, zero, seven
```

`padStart(width, "0")` is the Node equivalent of Python's `zfill`. The regex check plays the same role as `isdigit()`, and it fails fast with a message I understand.

## Method 3: the browser tool for a quick sanity check

When I'm unsure how a number *should* read, I don't fire up a REPL. I paste it into [this free online number-to-words tool](https://utilvy.com/en/tools/number-to-words/). It's instant, runs in the browser, and needs no install. I used it to double-check the spelling of `one thousand, two hundred and five` while writing a contract template last week.

Both libraries also have solid reference docs — the [num2words documentation](https://num2words.readthedocs.io/) spells out the `to=` options, and the npm page for `number-to-words` lists its four functions. I kept both open while debugging.

It's genuinely handy for the "which one is right" moment. I drop a number in, see the words, and decide whether a hyphen or an "and" belongs in my own output. For reference numbers specifically, the tool gives you the cardinal form, so remember that a value like `0012` will still read as "twelve" — you still need the digit-by-digit logic above for identifiers. Think of it as a spelling reference, not a replacement for the code.

## Three traps that cost me real time

**1. Leading zeros vanish the moment you call `int()` or `Number()`.** I showed this above, but it's worth repeating because it's the original bug. `int("0012")` returns `12`, and `Number("0012")` returns `12`. There's no warning. The fix is to keep identifiers as strings and pad them explicitly.

**2. The Node library silently drops decimals.** This one caught me off guard. I passed a price to `toWords()` expecting "twelve point zero five" and got just "twelve":

```javascript
// Node 22.13.1
console.log(toWords(12.05));  // twelve   <- the .05 disappeared
```

Python's `num2words` handles the same input correctly:

```python
# Python 3.11.1
from num2words import num2words
print(num2words(12.05))  # twelve point zero five
```

If your Node code touches money or measurements, split the integer and fractional parts yourself before converting. Don't trust `toWords()` with a float.

**3. Negative numbers read as "minus", which can fail strict validators.** Both libraries produce `minus five` for `-5`. One of our document templates had a validator expecting a word like "negative" and rejected the output outright. If you're generating text for a formal document, check what spelling the downstream system expects.

## Which approach to reach for

| Situation | Tool | What you get |
| --- | --- | --- |
| Quantity in Python | `num2words` 0.5.14 | Cardinal words, handles decimals, British "and" |
| Quantity in Node | `number-to-words` 1.2.5 | Cardinal words, no "and", drops decimals |
| Identifier / reference | `zfill` or `padStart` + digit map | "zero, zero, one, two" |
| One-off check in the browser | the tool above | Instant spelling, no install |

The rule I now follow is simple: identifiers are labels, so keep them as strings and speak them digit by digit. Quantities are numbers, so let a library handle them — but know which library you're using, because Python and Node don't produce the same words.

The phone-call complaints stopped after we shipped the digit-by-digit fix. Our callers hear "zero, zero, one, two" and can match it to the number on their contract. It was a five-line change, but the problem was never the text-to-speech engine. It was the `int()` call three steps earlier.

If you just need to eyeball a single number, [this browser-based converter](https://utilvy.com/en/tools/number-to-words/) is faster than spinning up a script. Keep it in your bookmarks for the next time a contract question hinges on how a number reads.

More free browser-based utilities at [utilvy.com](https://utilvy.com).