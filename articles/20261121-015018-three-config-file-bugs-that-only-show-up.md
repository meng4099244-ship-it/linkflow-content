Three Config File Bugs That Only Show Up in CI: A JSON Formatter Walkthrough

Last Friday I renamed a feature flag in a service config, hit save, and went to lunch. The file looked fine in my editor. Twenty minutes later the deploy pipeline failed at the "parse config" step with a Python traceback I had never bothered to read closely. The config was valid-looking JSON. It was not valid JSON.

This post covers the three bugs behind most hand-edited JSON config failures, how to catch each one from the command line before CI does, and where a quick browser check fits in. Every error message below is copy-pasted from a real run on Python 3.11.1, Node v22.13.1 and jq 1.7.

## The file that started it

```json
{
  "port": 8080,
  "host": "localhost",
}
```

See the comma after `"localhost"`? An editor with autocomplete never writes that comma. A human at 4:50pm on a Friday writes it every time.

## Method 1: Python

Python gives you the error and a location in one shot:

```console
$ python3 -m json.tool config.json
Expecting property name enclosed in double quotes: line 4 column 1 (char 41)
```

For anything bigger than a dozen lines I use a slightly friendlier script:

```python
# check_json.py — Python 3.11+
import json, sys

try:
    with open(sys.argv[1], encoding="utf-8") as f:
        json.load(f)
except json.JSONDecodeError as e:
    print(f"{e.msg} at line {e.lineno}, column {e.colno} (char {e.pos})")
    sys.exit(1)
```

Running it on the file above prints `Expecting property name enclosed in double quotes at line 4, column 1 (char 41)`. Note the `encoding="utf-8"` argument. It looks optional and it is not — I will come back to that in pitfall 3.

The [json module docs](https://docs.python.org/3/library/json.html) document the `JSONDecodeError` attributes `lineno`, `colno` and `pos`, which is all the script uses. No third-party linter required.

## Method 2: Node and jq

One line, no script file:

```console
$ node -e "JSON.parse(require('fs').readFileSync('config.json','utf8'))"
SyntaxError: Expected double-quoted property name in JSON at position 41 (line 4 column 1)
```

Same file, same position, different wording. jq is terser still:

```console
$ jq . config.json
jq: parse error: Expected another key-value pair at line 4, column 1
$ echo $?
5
```

That exit code is why I like jq as a CI gate: `jq -e . config.json > /dev/null || exit 1` fails the build before anything downstream accidentally ships a broken config.

When I am away from a terminal and just need to eyeball a 300-line config, I paste it into [a free online JSON formatter](https://utilvy.com/en/tools/json-formatter/) instead. It validates, pretty-prints and points at the broken spot, all client-side. Nothing gets uploaded, which matters when the config contains staging hostnames I would rather not send to a random web service.

## The three pitfalls

**1. The reported position is where the parser gave up, not where you messed up.** `char 41` is the closing brace on line 4. The actual stray comma sits at the end of line 3. A JSON parser reads `"localhost",`, expects either another key or `}`, and only complains when it finds the `}` in the wrong place. Whenever a parse error confuses you, look one line up. This cost me fifteen minutes once because I "fixed" line 4 twice.

**2. Your editor may be speaking a dialect your pipeline does not.** My config briefly contained this:

```jsonc
{
  // injected by deploy.sh
  "port": 8080
}
```

VS Code did not underline the comment, because some of its JSON language contexts accept comments and trailing commas — the dialect usually called JSONC. Python does not:

```console
$ python3 -c "import json; json.load(open('c.json'))"
json.decoder.JSONDecodeError: Expecting property name enclosed in double quotes: line 1 column 3 (char 2)
```

Node and jq refuse comments too. The grammar [JSON.parse accepts](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse) comes from RFC 8259, and comments are not in it. If your editor stays quiet about something the build rejects, first check whether the file is being treated as JSONC.

**3. The invisible first character.** A teammate's config failed with this:

```console
$ python3 -c "import json; json.load(open('bom.json'))"
json.decoder.JSONDecodeError: Unexpected UTF-8 BOM (decode using utf-8-sig): line 1 column 1 (char 0)
```

The file began with a UTF-8 byte order mark, which some Windows editors still add by default. It prints as nothing, has length you cannot see, and kills every strict parser. Node reports the same file as:

```console
$ node -e "JSON.parse(require('fs').readFileSync('bom.json','utf8'))"
SyntaxError: Unexpected token '﻿', "﻿{"port": 8080}" is not valid JSON
```

Two fixes. In Python, open with `encoding="utf-8-sig"`, which strips the mark when present and harmlessly reads plain UTF-8 otherwise. Or strip it once for good: `sed -i '1s/^\xEF\xBB\xBF//' config.json`. One curious detail: `require('./config.json')` in Node strips the BOM for you, which is exactly why the app boots fine in dev while the standalone validation script fails in CI. When I want a second opinion on such a file without touching a terminal, I run it through [this browser-based tool](https://utilvy.com/en/tools/json-formatter/), which tells me at a glance whether the file parses and reformats it cleanly.

## Cheat sheet

| Symptom | Real message (abridged) | Cause | Fix |
| --- | --- | --- | --- |
| Build fails after a hand edit | `Expecting property name enclosed in double quotes: line 4 column 1 (char 41)` | Trailing comma | Delete it; look one line above the reported position |
| Editor fine, CI fails | `Expecting property name enclosed in double quotes: line 1 column 3 (char 2)` | Comment in plain JSON | Remove it, or make the pipeline JSONC-aware |
| Nothing parses anywhere | `Unexpected UTF-8 BOM (decode using utf-8-sig): line 1 column 1 (char 0)` | BOM from a Windows editor | `utf-8-sig` in Python, or strip the first three bytes |

I have `check_json.py` wired into the repo's pre-commit hook now, with jq as a second gate in CI. The Friday deploy broke because I trusted my eyes and my editor, and both of them forgive trailing commas.

More free browser-based utilities at [utilvy.com](https://utilvy.com/en/).