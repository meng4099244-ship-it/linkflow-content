# Hash Generator: Why One Invoice String Gave Me Three Different SHA-256 Hashes in Python 3.11 and Node 22

I lost most of a Tuesday to a bug that was boring once I saw it. We were deduplicating incoming invoices by hashing the description string. One record hashed to `d04c4959...`. A partner's log showed `18bf4d9a...` for what looked like the same invoice. A third system reported `66cb1fc0...`. Three hashes, supposedly one string.

The string in question:

```
Invoice for café order #1042
```

Nothing exotic. A single `é` and one invisible newline caused the whole mess. By the end of it I had three runtimes each insisting it was right, and a ticket that had gone quiet for two days.

The concrete cost was small but annoying: our dedupe key kept missing, so the same invoice got processed twice and a customer saw a duplicate charge in their draft statement. That got my attention faster than any code review would have. I opened a scratch file and decided to reproduce every hash from the same literal string, one runtime at a time.

## Method 1: hashlib in Python 3.11.1, done properly

`hashlib` hashes bytes, never text. My first attempt passed a `str` straight in and got this:

```python
import hashlib

invoice = "Invoice for café order #1042"
hashlib.sha256(invoice)
# TypeError: Strings must be encoded before hashing
```

That error is actually helpful. It tells you the encoder is your job. Here is the version I run now:

```python
# Python 3.11.1
import hashlib

invoice = "Invoice for café order #1042"
digest = hashlib.sha256(invoice.encode("utf-8")).hexdigest()
print(digest)
# d04c4959dd4f96cffb0c7a5c89abc9f33fc6212d42130571a4747682701daa01
```

The `.encode("utf-8")` call is not ceremony. Encoding is literally part of the input, so "hash this string" is an incomplete instruction until you say which bytes it becomes. I also call `.hexdigest()` instead of `.digest()` because I want 64 readable hex characters, not 32 raw bytes that print as garbage. The first time I used `.digest()` by mistake, the terminal spat out something like `b'M\x04IY\xdd...'` and I genuinely thought the hash was corrupt.

If you need the other algorithms, `hashlib.md5`, `hashlib.sha1`, and `hashlib.sha512` all take the same byte input. For this invoice I later switched to SHA-512 and got `b5e1d3a7` and a long tail of hex I will not paste here. The point is that the encode step stays identical no matter which digest you pick. Change the algorithm all you like, but never skip the encoding.

## Method 2: the shell and Node.js 22

For a quick check I use the shell. The catch is that `echo` appends a newline, so it hashes a different string than you intended.

```bash
$ printf 'Invoice for café order #1042' | sha256sum
d04c4959dd4f96cffb0c7a5c89abc9f33fc6212d42130571a4747682701daa01  -

$ echo 'Invoice for café order #1042' | sha256sum
66cb1fc0c10f0e94cc980d4f585b8b53a5fa1903237ecba360c10e4fef5d8f00  -
```

That second line is where `66cb1fc0...` came from. Somebody had piped through `echo`. Same visible text, one extra byte at the end, completely different digest.

In Node I reach for `node:crypto`. It accepts a string and defaults to UTF-8, which is convenient but hides the encoding decision:

```js
// Node.js v22.22.3
const { createHash } = require("node:crypto");

const invoice = "Invoice for café order #1042";
const digest = createHash("sha256").update(invoice, "utf8").digest("hex");
console.log(digest);
// d04c4959dd4f96cffb0c7a5c89abc9f33fc6212d42130571a4747682701daa01
```

I pass `"utf8"` explicitly even though it is the default. Six characters of typing save an argument later. The [Node crypto documentation](https://nodejs.org/api/crypto.html#cryptocreatehashalgorithm-options) lists the accepted input encodings if you need something else.

## Method 3: settle the argument in a browser

When three runtimes disagree, I want a neutral referee that does not depend on my code at all. I paste the exact string into [a free online hash generator](https://utilvy.com/en/tools/hash-generator/) and compare the SHA-256 field. It computes MD5, SHA-1, SHA-256, and SHA-512 side by side, which is handy because I usually want to confirm more than one algorithm.

It runs entirely in the browser, so the invoice text never leaves my machine. That mattered here since the description contained a customer name. The tool returned `d04c4959...`, matching my Python function. That told me my code was right and the mismatch was happening before the hash step.

I keep [this browser-based hash tool](https://utilvy.com/en/tools/hash-generator/) bookmarked for exactly these moments. It is faster than spinning up a REPL when all I need is a second opinion on a byte string.

## Three traps that produced my three hashes

**1. Forgetting to encode in Python.** You cannot hash a `str`. Running `hashlib.sha256("hello")` on Python 3.11.1 raises `TypeError: Strings must be encoded before hashing`. Call `.encode("utf-8")` first, every time, even for plain ASCII.

**2. The trailing newline from `echo`.** `printf` writes exactly what you give it; `echo` adds `\n`. That single byte moved my hash from `d04c4959...` to `66cb1fc0...`. If a digest is wrong by a wide margin, check for hidden whitespace before you touch the algorithm.

**3. UTF-8 versus UTF-16LE.** A colleague working in PowerShell hashed the same string as UTF-16LE and got `18bf4d9a524533f7a8618f863087067cc6eb80c902780b14523a61ca0fa20f92`. The `é` becomes one byte sequence in UTF-8 and a different one in UTF-16LE, so the digests have nothing in common. Web platforms generally assume UTF-8, and [MDN's TextEncoder reference](https://developer.mozilla.org/en-US/docs/Web/API/TextEncoder) only writes UTF-8. Pick one encoding at the system boundary and stick to it.

## Which method to reach for

| Method | Best for | Watch out for |
| --- | --- | --- |
| Python `hashlib` | Backend dedupe, batch jobs | Encode the `str` first |
| `sha256sum` / Node `crypto` | Quick checks, scripts | `echo` newline, explicit encoding |
| Browser hash tool | Cross-checking, no-install fixes | Confirms bytes, not your pipeline |

For my invoice bug the fix was a one-line `.encode("utf-8")` plus a switch from `echo` to `printf`. The hashing was never broken. The bytes going in were.

More free browser-based utilities at utilvy.com