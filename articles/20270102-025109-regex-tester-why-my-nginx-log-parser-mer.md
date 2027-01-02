# Regex Tester: Why My nginx Log Parser Merged Two Requests (Python 3.11 & Node 22)

A client sent me four lines of an nginx combined access log on a Friday afternoon and asked which 404 paths were hurting checkout. No Kibana, no log shipper, just a pasted text file. I wrote a quick regex in Python, got an answer that looked plausible, and shipped it. Ten minutes later they replied that `/api/v2/orders/8812` had been hit twice, while my script reported a single weird path with `HTTP/1.1` inside it.

The pattern was greedier than I thought. Here is what I ended up doing, and the three traps I hit along the way.

## The sample data

I kept the four lines in a file called `access.log` so every run was repeatable:

```text
203.0.113.42 - - [19/Dec/2026:08:14:02 +0000] "GET /api/v2/orders/8812 HTTP/1.1" 404 162 "-" "curl/8.5.0"
198.51.100.7 - - [19/Dec/2026:08:14:05 +0000] "GET /api/v2/orders/8813 HTTP/1.1" 200 412 "-" "Mozilla/5.0"
203.0.113.42 - - [19/Dec/2026:08:14:09 +0000] "POST /api/v2/orders HTTP/1.1" 404 158 "-" "Python-urllib/3.11"
192.0.2.91 - - [19/Dec/2026:08:14:11 +0000] "GET /api/v2/orders/8812 HTTP/1.1" 404 162 "-" "curl/8.5.0"
```

The quoted request field is the only part I care about, plus the status code right after it. Splitting on spaces fails because the user-agent and the timestamp both contain spaces, so a regular expression is the right tool for a one-off job like this.

## Method 1: Python 3.11.1 with named groups

I use named groups whenever a pattern will outlive the terminal window. `path` and `status` read much better than `m.group(2)` three weeks later.

```python
# count_404.py — Python 3.11.1
import re
from collections import Counter

LINE = re.compile(
    r'"(?P<method>[A-Z]+) (?P<path>[^"\s]+) HTTP/(?P<proto>\d\.\d)" '
    r'(?P<status>\d{3}) (?P<bytes>\d+|-)'
)

counts = Counter()
with open("access.log", encoding="utf-8") as fh:
    for line_no, line in enumerate(fh, 1):
        m = LINE.search(line)
        if m is None:
            print("skip:", line_no, line.strip()[:60])
            continue
        if m["status"] == "404":
            counts[m["path"]] += 1

for path, hits in counts.most_common():
    print(f"{hits:>2}  {path}")
```

The `[^"\s]+` for the path is the important bit. It stops at the first quote or space, so it cannot swallow the rest of the line. Running it gives me:

```text
 2  /api/v2/orders/8812
 1  /api/v2/orders
```

That matches what the client saw. The `if m is None` branch also saves you from `TypeError: 'NoneType' object is not subscriptable` when nginx writes a `-` in the request field for a malformed connection.

## Method 2: Node 22.22.3 with matchAll

When the same check has to run inside a build script, I reach for Node. Since V8 supports named capture groups, the regex is nearly identical, and `matchAll` gives an iterator instead of an array of loose groups.

```js
// count-404.mjs — Node 22.22.3
import { readFileSync } from "node:fs";

const LINE = /"(?<method>[A-Z]+) (?<path>[^"\s]+) HTTP\/(?<proto>\d\.\d)" (?<status>\d{3}) (?<bytes>\d+|-)/g;
const log = readFileSync("access.log", "utf8");
const counts = new Map();

for (const m of log.matchAll(LINE)) {
  if (m.groups.status === "404") {
    counts.set(m.groups.path, (counts.get(m.groups.path) ?? 0) + 1);
  }
}

for (const [path, hits] of [...counts].sort((a, b) => b[1] - a[1])) {
  console.log(hits, path);
}
```

Output is the same two paths. One detail I almost missed: the `g` flag is mandatory here. Without it, `matchAll` throws `TypeError: String.prototype.matchAll called with a non-global RegExp argument`, which is easy to diagnose once you have seen it once.

## Method 3: check the pattern in the browser

Before I paste a regex into a cron job, I like to see the actual match spans. On the crawler line I use further down, the greedy pattern gives one hit at offset 46 running to 99. The fixed pattern still starts at 46 but ends at 63. Seeing those two numbers settle the argument faster than any amount of staring at code.

The [browser-based regex tester on Utilvy](https://utilvy.com/en/tools/regex-tester/) shows the match count, each offset, and a highlighted preview, with `gimsu` flags available. It runs locally, so I can drop a slice of a production log in without pasting customer URLs into some random form. I used [this free online regex checker](https://utilvy.com/en/tools/regex-tester/) to confirm the `[^"\s]+` version before updating the Python script.

For flag and lookbehind semantics, I keep the [MDN Regular expressions guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions) and the [Python `re` documentation](https://docs.python.org/3.11/library/re.html) open in tabs.

## Three traps that cost me time

**1. `.*` reaches further than you expect.** My first pattern was `"GET (.*) HTTP/1.1"`. On a line where a crawler echoed a second request inside the user-agent, like `... "GET /a HTTP/1.1" 404 162 "-" "probe GET /b HTTP/1.1"`, `re.findall` returned:

```text
['/a HTTP/1.1" 404 162 "-" "probe GET /b']
```

One match, full of quote marks. A negated character class `[^"\s]+` or the non-greedy `.*?` would have avoided it. `[^"\s]+` is stricter and therefore my default.

**2. Python rejects variable-length lookbehind.** I tried to grab the status only when preceded by `status=` with one to three digits: `(?<=status=\d{1,3}) \d{3}`. Python 3.11.1 dies at compile time:

```text
  File "/root/.pyenv/versions/3.11.1/lib/python3.11/re/_compiler.py", line 153, in _compile
    raise error("look-behind requires fixed-width pattern")
re.error: look-behind requires fixed-width pattern
```

Node 22.22.3 accepts the very same expression and returns `" 404"` on `status=404 404`. If a pattern has to work in both, put the prefix in a capture group instead of a lookbehind and check `m["status"]`.

**3. `\d` is not the same character class in both languages.** Python's `\d` matches Unicode decimal digits, so `re.fullmatch(r"\d{3}", "٤٠٤")` returns a match object and `int("٤٠٤")` quietly gives `404`. JavaScript's `/^\d{3}$/u.test("٤٠٤")` returns `false`. Our Node validator rejected a log line that Python had accepted, and we spent an hour blaming the file transfer. Use `[0-9]{3}` when you mean ASCII digits.

## Quick comparison

| Approach | Best for | Watch out for |
| --- | --- | --- |
| Python 3.11.1 `re` + `Counter` | One-off log analysis, scripts | Fixed-width lookbehind, Unicode `\d` |
| Node 22.22.3 `matchAll` | Build scripts and services | The `g` flag, `m.groups` on null matches |
| [a regex sandbox in the browser](https://utilvy.com/en/tools/regex-tester/) | Verifying match spans before shipping | Paste only data you are allowed to share |

I still reach for the terminal first, but I now check the match offsets before sending a number to anyone. Thirty seconds in a browser beats another round of "your counts are wrong" emails.

More free browser-based utilities at utilvy.com