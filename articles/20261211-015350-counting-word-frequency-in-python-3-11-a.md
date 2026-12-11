# Counting Word Frequency in Python 3.11 and Node 22: Why My Feedback Report Split "error" Into Six Entries

Last month I dumped 1,400 support chat transcripts into one text file. My manager wanted a single answer: what do customers keep complaining about? A word frequency count looked like the fastest way in. I had done it a dozen times before, so I expected a ten-minute job.

Twenty minutes later I had a top-20 list that was nearly useless. "error", "Error", "ERROR", "errors", "error:" and "error." were sitting there as six separate rows. Nobody complains six different ways. My tokenizer had lied to me, and the slide I was about to send would have been wrong.

Here is how I fixed it, in the order I actually tried things.

## Method 1: collections.Counter in Python 3.11

My first pass was the obvious one. I was running Python 3.11.8, and `collections.Counter` does the heavy lifting.

```python
# Python 3.11.8
from collections import Counter
import re

text = open("chats.txt", encoding="utf-8").read()
words = re.findall(r"\w+", text)
counts = Counter(words)

for word, n in counts.most_common(10):
    print(f"{word:>12}  {n}")
```

It finished in about 0.3 seconds and printed this:

```
       error  412
       Error  287
       ERROR   96
      errors   73
      error:   41
      error.   38
```

Six rows for one idea. The `\w+` pattern strips most punctuation, but `error:` survived because a few chats used a full-width colon, which `\w` does not touch, so the colon rode along. Case was never folded either.

The fix was to normalize before counting:

```python
# Python 3.11.8 - normalized
from collections import Counter
import re

text = open("chats.txt", encoding="utf-8").read().lower()
words = re.findall(r"[a-z']+", text)

STOP = {"the", "a", "is", "to", "and", "i", "my", "it", "for"}
counts = Counter(w for w in words if w not in STOP and len(w) > 2)

for word, n in counts.most_common(8):
    print(f"{word:>10}  {n}")
```

Now the report was honest:

```
     error  947
     login  388
      slow  265
     crash  181
  refunded   94
```

Lowercasing collapsed six rows into one. The [official collections.Counter documentation](https://docs.python.org/3/library/collections.html#collections.Counter) is worth a read, because `most_common(n)` uses a heap-backed sort and stays fast on a large file.

I want to say something about that STOP set, because it is where judgement enters. I built it by looking at the first 50 rows and asking which words told me nothing. "the" and "and" were obvious. "my" was not — in a support log, "my" usually introduces the actual problem ("my invoice", "my login"). But it appeared 600 times and drowned out everything else, so it had to go. There is no clever algorithm here. Someone has to read the list and decide.

## Method 2: a Map and a regex in Node 22

The same report later moved into an internal Node service on 22.13.1. There is no Counter there, so I used a `Map`.

```javascript
// Node.js 22.13.1
const fs = require("fs");
const text = fs.readFileSync("chats.txt", "utf8").toLowerCase();

const counts = new Map();
for (const raw of text.match(/[a-z']+/g) || []) {
  if (raw.length < 3) continue;
  counts.set(raw, (counts.get(raw) || 0) + 1);
}

const top = [...counts.entries()]
  .sort((a, b) => b[1] - a[1])
  .slice(0, 8);
console.log(top);
```

Output:

```
[ ['error', 947], ['login', 388], ['slow', 265], ['crash', 181], ... ]
```

One trap: my first version used `text.split(" ")`. That broke on newlines and double spaces and handed me an empty-string key with a count in the thousands. The [MDN page on String.prototype.split](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split) explains why consecutive delimiters yield empty tokens. Switching to `match(/[a-z']+/g)` removed the problem.

The `|| []` on that line matters too. When `match` finds nothing, it returns `null`, and a bare `for...of` over `null` throws `TypeError: null is not iterable`. An empty transcript is not rare in a support export. I learned that from a 2am alert.

## Method 3: when I do not want to open an editor

Most days I am not writing a script at all. I have a paragraph pasted into a ticket and I only want the ranking. For that I use [a free online word frequency counter](https://utilvy.com/en/tools/word-frequency-counter/): paste the text, get total words, unique words and a sorted list back, no signup.

What matters to me is that it runs in the browser. Support logs carry names and order numbers, and I do not want those shipped to a stranger's server. This [browser-based word frequency tool](https://utilvy.com/en/tools/word-frequency-counter/) keeps the text on my own machine, which is the same reason I stopped emailing transcripts to myself.

It doubles as a cross-check. When my Python number and the web number disagree, one of us has a tokenization bug, and so far it has always been me.

## Four pitfalls that cost me time

**1. Case folds silently.** Skip `.lower()` and "Error" and "error" become different keys. My first report had `error` at 412 when the real count was 947. Normalize before you count, never after.

**2. Apostrophes split words in half.** With a plain `\w+` regex, `don't` turns into `don` and `t`. I once reported "t" as my fourteenth most common word. Use a pattern that keeps apostrophes, such as `[a-z']+`, and watch the curly one: the `’` in `don’t` is U+2019, not ASCII `'`, so it fails the match and you still get two tokens. A single `text.replace("\u2019", "'")` before counting fixed that.

**3. Empty tokens from whitespace.** In JavaScript, `"a  b\n".split(" ")` returns `['a', '', 'b\n']`. Feed that into a Map and the empty string tops your chart. Match word characters instead of splitting on spaces.

**4. Not every log is UTF-8.** One older export came from a Windows machine and my read failed outright:

```
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xe9 in position 4812:
invalid continuation byte
```

That `0xe9` was a Latin-1 `é` in a customer name. I reopened with `encoding="cp1252"` and the script ran. Check the file before you assume the encoding.

## Which one to reach for

| Approach | Best for | Watch out for |
| --- | --- | --- |
| Python `Counter` | Batch files, repeatable reports | Case folding, stop words |
| Node `Map` | Already inside a JS service | Empty tokens from `split` |
| Web tool | A pasted paragraph, zero setup | Paste is manual |

For 1,400 transcripts I will stick with Python. For one pasted ticket, [a word frequency checker that runs entirely in the browser](https://utilvy.com/en/tools/word-frequency-counter/) wins because it is already open in my tab.

More free browser-based utilities at [utilvy.com](https://utilvy.com/en/).