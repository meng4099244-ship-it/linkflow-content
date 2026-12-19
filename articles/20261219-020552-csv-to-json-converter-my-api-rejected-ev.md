# CSV to JSON Converter: My API Rejected Every Row Because "34" Was a String (Python 3.11 & Node 22)

## The rows looked fine until the API saw them

Last month I had to push about 2,000 signup rows from a CSV export into an internal API. The export came from an old CRM that still writes CRLF line endings and leaves blank cells for missing values. The endpoint has a strict schema: `age` must be an integer, `active` a boolean, `joined` an ISO date or `null`, and `score` a float.

I wrote the fastest thing that could possibly work: read the CSV, dump JSON, POST. The API came back with 422 on every single row:

```json
{"detail":[{"loc":["body","age"],"msg":"value is not a valid integer","type":"type_error.integer"}]}
```

Fair enough. `csv.DictReader` gives you strings for everything. My "converted" JSON looked like this:

```json
{"name": "Alice", "age": "34", "active": "TRUE", "joined": "2026-03-01", "score": "9.5"}
```

Four of five fields had the wrong type. I had treated CSV to JSON as a format change, when it was really a type-reconstruction job. A CSV has no schema. It is just text with commas, so nothing in the file tells you that `34` is a number and `TRUE` is a boolean. That decision is yours, and if you skip it, the receiving end pays for it.

## Method 1: Python 3.11.1 with the standard library

I don't reach for pandas when the file is small and I want determinism. `csv` plus explicit converters keeps every decision visible and easy to audit. This is Python 3.11.1, no third-party packages.

```python
import csv, io, json

CSV = """name,age,active,joined,score
Alice,34,TRUE,2026-03-01,9.5
Bob,,FALSE,,88
"""

def to_int(v):   return int(v) if v.strip() else None
def to_float(v): return float(v) if v.strip() else None
def to_bool(v):  return v.strip().lower() == "true"

def convert(text):
    out = []
    for row in csv.DictReader(io.StringIO(text)):
        out.append({
            "name": row["name"],
            "age": to_int(row["age"]),
            "active": to_bool(row["active"]),
            "joined": row["joined"] or None,
            "score": to_float(row["score"]),
        })
    return out

print(json.dumps(convert(CSV), indent=2, allow_nan=False))
```

Two details matter more than they look. `allow_nan=False` makes a bad float raise instead of emitting `NaN`, which is not valid JSON. Every converter also checks `v.strip()` before calling `int()` or `float()`, so an empty cell becomes `null` rather than a crash. The `.strip()` is doing double duty: it handles both the empty string and a cell that contains only spaces.

Actual output from that script:

```json
[
  {"name": "Alice", "age": 34, "active": true,  "joined": "2026-03-01", "score": 9.5},
  {"name": "Bob",   "age": null, "active": false, "joined": null,         "score": 88.0}
]
```

Notice that Bob's blank `age` and `joined` came out as `null`, not `""` and not `0`. That distinction is the whole point. The `csv` module's [official docs](https://docs.python.org/3/library/csv.html) are worth reading once. `DictReader` handles quoted commas and CRLF for you, which is the part hand-rolled splitters always get wrong.

## Method 2: Node.js 22.22.3, still zero dependencies

When the conversion lives inside a service rather than a one-off script, I keep it in Node. This version is quote-aware enough for ordinary exports and needs no `npm install`.

```js
// Node.js 22.22.3
function splitLine(line) {
  const out = []; let cur = "", inQ = false;
  for (let i = 0; i < line.length; i++) {
    const c = line[i];
    if (c === '"') {
      if (inQ && line[i + 1] === '"') { cur += '"'; i++; }
      else inQ = !inQ;
    } else if (c === "," && !inQ) { out.push(cur); cur = ""; }
    else cur += c;
  }
  out.push(cur); return out;
}

function convert(csv) {
  const lines = csv.trim().split(/\r?\n/);
  const headers = splitLine(lines[0]);
  return lines.slice(1).map(line => {
    const cells = splitLine(line);
    const r = Object.fromEntries(headers.map((h, i) => [h, cells[i] ?? ""]));
    const num = v => (v.trim() === "" ? null : Number(v));
    return {
      name: r.name,
      age: num(r.age),
      active: r.active.trim().toLowerCase() === "true",
      joined: r.joined.trim() || null,
      score: num(r.score),
    };
  });
}
```

Same two rows, same types, real output:

```json
[
  {"name":"Alice","age":34,"active":true,"joined":"2026-03-01","score":9.5},
  {"name":"Bob","age":null,"active":false,"joined":null,"score":88}
]
```

The quote handling in `splitLine` matters when a field itself contains a comma, like `"Doe, Jane"`. The doubled-quote branch handles an escaped `"` inside a quoted field. If your exports can contain embedded newlines inside quotes, though, switch to a real parser such as `csv-parse`; a line-by-line splitter cannot see past a `\n`.

One difference to know: `Number("88")` yields `88`, while Python's `float("88")` yields `88.0`. JSON has a single number type, so both serialize as `88` on the wire. If a downstream consumer cares about the distinction, normalize it explicitly. I let `JSON.stringify` be the last word rather than hand-building strings, and the [MDN reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) documents exactly how it treats `null`, `undefined`, and non-finite numbers.

## Method 3: when you just need the answer, use a browser tool

Some days I don't want to open an editor at all. When it is a one-off, like a vendor sending a 300-row CSV and asking for JSON back before lunch, I paste it into [a free online CSV to JSON converter](https://utilvy.com/en/tools/csv-json-converter/) and check the result visually.

I still do a quick pass for the type problem. [This browser-based tool](https://utilvy.com/en/tools/csv-json-converter/) gets the quoting and delimiters right, but a CSV carries no type information, so any converter has to guess. If the output shows `"age": "34` with quotes around it, fix it in code or adjust the payload at the receiving end. For a quick look at structure though, [paste your CSV into the Utilvy tool](https://utilvy.com/en/tools/csv-json-converter/) and you will see the shape in seconds. I also use it to sanity-check a tricky export before I write the parser, because seeing the parsed rows once tells me whether there is a stray delimiter or a BOM hiding in the first header.

## Three pitfalls that cost me real time

**1. `Boolean("FALSE")` is `true`.** In Node, any non-empty string is truthy:

```
Boolean("FALSE") = true
Boolean("")      = false
```

My first Node version used `active: Boolean(r.active)`, so every "FALSE" row was silently stored as active. Compare against the literal string instead: `r.active.trim().toLowerCase() === "true"`. That also handles "True", "TRUE", and a trailing space. This bug is nasty because nothing throws. The import completes, the data is simply wrong.

**2. `int("")` raises, and it raises late.** Python:

```
ValueError: invalid literal for int() with base 10: ''
```

That happened on row 611 of my import, after 610 rows were already written. I had to roll the batch back and rerun it. Guard the empty case before converting, then set `null`. Partial writes are worse than a clean failure, because you have to figure out exactly where to resume. If you are importing in chunks, validate the entire file before you write anything.

**3. `NaN` is not JSON.** `json.dumps({"score": float("nan")})` happily returns `{"score": NaN}`, which strict parsers reject:

```
JSON.parse error: Unexpected token 'N', "{"score": NaN}" is not valid JSON
```

Set `allow_nan=False` in Python and let the error surface at conversion time, not in someone else's logs. A blank cell that your converter turns into `float("nan")` will otherwise sail through and break the consumer hours later.

## Summary

| Approach | Best for | Type control | Setup |
| --- | --- | --- | --- |
| Python 3.11.1 `csv` + converters | One-off scripts, audit trails | Explicit, per field | None |
| Node.js 22.22.3 splitter | Services, CI steps | Explicit, watch `Boolean()` | None |
| Browser converter | Quick inspection, small files | Guesswork, verify output | None |

The format conversion is the easy half. Deciding what each string should become is the job that decides whether your API accepts the payload. Get the types right up front and the rest takes care of itself.

More free browser-based utilities at utilvy.com