# Remove Duplicate Lines From a Log File in Python 3.11 and Node 22: Why sort -u Reordered My Timeline

Last month I was triaging a deploy log that had grown to 12,000 lines. The same handful of errors repeated over and over, and I wanted each distinct message once, in the order it first appeared. The order mattered: the first `Error: timeout on api-1` told me which service went down before the cascade started.

I reached for `sort -u` out of habit. It gave me a clean unique list, but it also sorted everything alphabetically. My timeline was gone. `Connection refused on db-2`, which first showed up around line 900, suddenly sat near the top of the file. I couldn't tell which failure came first anymore, and that was the whole point of the exercise.

The log came from a batch job that retried failed API calls every 30 seconds. One bad deploy produced the same three errors thousands of times, buried under routine healthchecks. I wanted a one-line-per-issue summary I could paste into a postmortem, in the order the problems surfaced.

Here is what I use now, plus two traps that cost me an afternoon.

## Method 1: Python 3.11, preserving first-seen order

Setup: Python 3.11.1, no third-party packages. A `set` tracks what we've already emitted; a list keeps the order.

```python
# dedupe.py — Python 3.11.1
def unique_lines(path):
    seen = set()
    result = []
    with open(path, encoding="utf-8") as f:
        for raw in f:
            line = raw.rstrip("\n")
            if line not in seen:
                seen.add(line)
                result.append(line)
    return result

if __name__ == "__main__":
    lines = unique_lines("deploy.log")
    with open("deploy-unique.log", "w", encoding="utf-8") as f:
        f.write("\n".join(lines) + "\n")
    print(f"{len(lines)} unique lines")
```

On my 12,000-line file:

```
$ python3 dedupe.py
12 unique lines
```

And the first five lines came out in the original order:

```
Error: timeout on api-1
Connection refused on db-2
WARN retry 3 for job-77
cache miss for key user:42
Error: timeout on api-3
```

That is the whole trick. `seen` answers "have I printed this before?" in O(1); `result` remembers the sequence. A Python set won't give you a reliable order on its own, so keep the list alongside it.

## Method 2: Node.js 22 with Set and filter

Same idea in JavaScript. I run Node v22.22.3 here. `Set.has()` is fast, and `Array.filter()` keeps source order for free.

```js
// dedupe.mjs — Node v22.22.3
import { readFileSync, writeFileSync } from "node:fs";

const lines = readFileSync("deploy.log", "utf8").split("\n");
const seen = new Set();
const unique = lines.filter((line) => {
  if (seen.has(line)) return false;
  seen.add(line);
  return true;
});
writeFileSync("deploy-unique.log", unique.join("\n") + "\n");
console.log(`${lines.length} lines in, ${unique.length} unique out`);
```

Here is the output I got the first time I ran it:

```
$ node dedupe.mjs
12001 lines in, 13 unique out
```

12,001 lines in? My file has 12,000. And 13 unique, not 12. That extra entry is a bug, and it leads straight into the pitfalls.

## Method 3: a browser tool when you just want the answer

Some days I don't want to open an editor for a one-off cleanup. When the log is already on screen and I only need the deduped text, I paste it into [this browser-based duplicate-line remover](https://utilvy.com/en/tools/remove-duplicate-lines/). It keeps the first occurrence and the original order, which is exactly the behavior above. Nothing is uploaded, so a log full of internal hostnames never leaves the machine.

For a recurring job, stick with the script. For a single paste, the browser beats remembering which flags to type. I also use it when a teammate sends me a pasted list in chat and asks "which of these are duplicates?" — no need to save a file just to answer.

## Three traps I hit

**1. sort -u throws away your order.** It is the fastest command to type and the wrong one when sequence matters. On the same file:

```
$ sort -u deploy.log | head -3
cache miss for key user:42
Connection refused on db-2
disk usage 91% on node-4
```

Those are alphabetically first, not chronologically first. And don't reach for `uniq` as a fix: it only removes *adjacent* duplicates, so it misses repeats that aren't next to each other. Both commands are useful, but neither preserves first-seen order.

**2. The trailing newline creates a phantom blank line.** This is the 13th "unique line" in my Node run. `split("\n")` on text that ends with `\n` produces an empty final element:

```
>>> "a\nb\na\n".split("\n")
['a', 'b', 'a', '']
>>> set("a\nb\na\n".split("\n"))
{'', 'b', 'a'}
```

Fix it by trimming before the split. I use `readFileSync("deploy.log", "utf8").trimEnd().split("\n")`. The Python version avoids this entirely because file iteration yields no extra empty line after a trailing `\n`.

**3. CRLF line endings split identical messages.** A log saved on Windows leaves a `\r` before the `\n`:

```
>>> repr(open("win.log").readline())
'Error: timeout on api-1\r\n'
```

`raw.rstrip("\n")` leaves that `\r` attached, so `Error: timeout on api-1\r` and `Error: timeout on api-1` count as two different lines. I switched to `rstrip("\r\n")`, which handles both. If you already call `trimEnd()` in Node as in trap 2, that clears the `\r` too.

One more thing: neither method is case-insensitive by default. Normalize before the set with `line.casefold()` in Python or `line.toLowerCase()` in Node. Just know that you'll keep whichever casing showed up first.

## Which one to reach for

| Approach | First-seen order | Setup | Watch out for |
| --- | --- | --- | --- |
| `sort -u` | No, sorts alphabetically | None | Wrong when sequence matters |
| Python `set` + list | Yes | Python 3.11.1 | Use `rstrip("\r\n")` |
| Node `Set` + `filter` | Yes | Node v22.22.3 | `trimEnd()` before `split` |
| Browser tool | Yes | Paste and go | One-off texts, not pipelines |

For the log triage that started this, I kept the Python script on a cron job. For the occasional pasted list, [a free online tool for duplicate lines](https://utilvy.com/en/tools/remove-duplicate-lines/) does the same job with no setup. The [Remove Duplicate Lines page](https://utilvy.com/en/tools/remove-duplicate-lines/) is where I send non-developer teammates who just want the answer. The idea is the same either way: remember what you've seen, keep the order, and don't let a stray `\r` or a trailing newline into your set.

For the language details behind these behaviors, MDN's [Set reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) and Python's [docs on sets](https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset) are the sources I checked.

More free browser-based utilities at [utilvy.com](https://utilvy.com/en/).