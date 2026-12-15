# JWT Decoder: Why base64.b64decode Threw "Incorrect padding" on My Auth Token (Python 3.11 & Node 22 Fix)

Last Tuesday I burned forty minutes chasing a 403 that was never an authorization bug. The API kept rejecting a user whose token plainly carried `"role":"admin"`. I only wanted to *read* the token, to crack open the header and payload and see what the server actually saw. That is when `base64.b64decode()` hit me with `binascii.Error: Incorrect padding`.

Here is what I learned decoding JWTs in Python 3.11.1 and Node 22.13.0, plus the three mistakes that ate my afternoon.

## The scenario: a token that looks like gibberish

A JWT is three Base64URL chunks joined by dots: `header.payload.signature`. Mine looked like this, with the signature shortened:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IuS4reWbveWbviIsInJvbGUiOiJhZG1pbiIsImV4cCI6MTczNTY3ODkwMH0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

It looks random, but the middle chunk is just JSON. The catch is that JWTs use Base64URL, not standard Base64. Under [RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519), the alphabet swaps `+` to `-` and `/` to `_`, and the trailing `=` padding is dropped. Standard decoders choke on that. I had forgotten this and it cost me the whole morning.

## Method 1: Python 3.11.1, done by hand

I like seeing the bytes myself, so I wrote a small helper. This function normalizes the chunk, then decodes it:

```python
import base64, json

token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IuS4reWbveWbviIsInJvbGUiOiJhZG1pbiIsImV4cCI6MTczNTY3ODkwMH0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"

def decode_part(part: str) -> dict:
    part += "=" * (-len(part) % 4)      # restore stripped padding
    std = part.replace("-", "+").replace("_", "/")
    return json.loads(base64.b64decode(std).decode("utf-8"))

header, payload, sig = token.split(".")
print(decode_part(header))
print(decode_part(payload))
```

Run it and you get:

```
{'alg': 'HS256', 'typ': 'JWT'}
{'sub': '1234567890', 'name': '中国图', 'role': 'admin', 'exp': 1735678900}
```

Two lines matter here. The `-len(part) % 4` expression adds back exactly the padding that was removed, which is why my first attempt failed. The `.decode("utf-8")` step earns its place once a name contains Chinese characters. `json.loads` does accept raw bytes on 3.11, but I prefer being explicit so the script behaves the same on older interpreters.

## Method 2: Node.js 22.13.0, one line with Buffer

On the Node side this is cleaner. Since Node 16, `Buffer` understands the `"base64url"` encoding directly, so no manual padding is needed:

```js
const token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IuS4reWbveWbviIsInJvbGUiOiJhZG1pbiIsImV4cCI6MTczNTY3ODkwMH0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c";
const [header, payload] = token.split(".");
const obj = JSON.parse(Buffer.from(payload, "base64url").toString("utf8"));
console.log(obj);
```

```
{ sub: '1234567890', name: '中国图', role: 'admin', exp: 1735678900 }
```

If your project already uses `jsonwebtoken`, then `jwt.decode(token)` returns the same object with no secret required. That is convenient for local debugging. Just remember that `decode` never checks the signature. That job belongs to `jwt.verify`, which takes your secret or public key and rejects a tampered token.

## Method 3: when you just want to paste and read

Sometimes I do not want to open a REPL at all. When I am on a colleague's machine or debugging from my phone, I paste the token into [a free online JWT decoder](https://utilvy.com/en/tools/jwt-decoder/) and get header and payload side by side. [This browser-based tool](https://utilvy.com/en/tools/jwt-decoder/) renders all three segments as readable JSON instantly, and the parsing happens locally in the page. That matters to me because production tokens are sensitive. It is handy when the token is a one-off pulled from a support ticket. For the canonical reference and a token playground, [jwt.io](https://jwt.io/) is worth a bookmark as well.

## Three traps that bit me

**1. "Incorrect padding" is a padding problem, not a broken token.**
Calling `base64.b64decode(payload)` on the raw chunk raises:

```
binascii.Error: Incorrect padding
```

On Python 3.11.1 with `validate=True` you may instead see `binascii.Error: Only base64 data is allowed` as soon as a `-` or `_` appears. The fix is to pad to a multiple of four and swap the two URL-safe characters, exactly as `decode_part` does above.

**2. Decoding is not verifying.**
I once told a teammate that the payload said admin, so it was trustworthy. Wrong. Anyone can assemble those three chunks and print whatever role they like. The signature means nothing until `jwt.verify(token, secret)` runs, or a public key in the RS256 case. Reading a token tells you what a client *claims*, not what a server ought to accept.

**3. `exp` is seconds, not milliseconds.**
I carried over a JavaScript habit and divided `1735678900` by 1000, which produced:

```
>>> datetime.fromtimestamp(1735678900 / 1000)
datetime.datetime(1970, 1, 21, 2, 7, 58)
```

January 1970. That made me think the token had expired decades earlier. JWT `exp` is Unix **seconds**, so `datetime.fromtimestamp(1735678900)` correctly returns 2025-01-01.

## Quick comparison

| Method | Best for | Verifies signature | Main gotcha |
| --- | --- | --- | --- |
| Python 3.11 manual | Learning, quick scripts | No | Padding plus alphabet swap |
| Node 22 Buffer | One-liners in JS | No | Use `"base64url"`, not `"base64"` |
| Browser decoder | One-off inspection | No | Never paste live secrets |

The 403 in my story was not the token at all. It was a stale role cached in the client. Decoding showed me that the server's copy was correct, which sent me looking in the right place. Thirty seconds in a browser tool would have saved me forty minutes.

More free browser-based utilities at utilvy.com