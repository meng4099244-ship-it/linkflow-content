I generated 40 one-time passwords for a workshop last month, dropped them into a CSV, and mailed it to the organizers. Half the logins failed the next morning. The passwords were fine when my script wrote them. Excel quietly rewrote them on open.

One password started with `=`. Excel treated it as a formula and showed `#NAME?`. Another was 16 digits and came back as `1.23457E+15`. I had spent years thinking about randomness and completely ignored what happened after generation.

Here is how I handle this now, in Python 3.11.1 and Node 22.13.1, plus where a browser tool fits.

## The problem is not randomness

A strong generator gives you 16 random characters from a 70-symbol alphabet. That is roughly 98 bits of entropy. Nothing is guessing that string.

But the string still has to travel. Into a CSV, through Excel, into a password manager, into a login form. Every hop is a chance to change it. A formula-looking prefix, a numeric coercion, a trailing `=` that gets trimmed. The crypto was never the weak link.

I used to treat generation as the finish line. Now I treat it as step one, because the last mile is where the failures actually happen.

## Method 1 — fix the CSV in Python 3.11.1

My first export used a hand-rolled join. That was the bug. Use the `csv` module and force every field to be quoted.

```python
import csv
import secrets
import string

ALPHABET = string.ascii_letters + string.digits + "!@#$%^&*"
SPECIAL = "!@#$%^&*"


def make_password(length=16):
    # secrets draws from os.urandom, not the Mersenne Twister
    while True:
        chars = [secrets.choice(ALPHABET) for _ in range(length)]
        if any(c in SPECIAL for c in chars) and any(c.isdigit() for c in chars):
            return "".join(chars)


with open("passwords.csv", "w", newline="", encoding="utf-8-sig") as f:
    writer = csv.writer(f, quoting=csv.QUOTE_ALL)
    writer.writerow(["user", "password"])
    for i in range(40):
        writer.writerow([f"student{i+1}", make_password()])
```

Two lines do the real work. `quoting=csv.QUOTE_ALL` wraps every value in double quotes so a leading `=` stays text. `encoding="utf-8-sig"` writes the BOM that tells Excel this is UTF-8, so symbols like `£` survive.

Open that file and the `=`-leading password shows up literally. No `#NAME?`.

The `while True` loop enforces "at least one symbol and one digit" without shrinking the search space the way fixed positions do. Python's [secrets module docs](https://docs.python.org/3/library/secrets.html) recommend this kind of rejection sampling when you need composition rules. MDN's [Math.random() page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random) explains why the older habit of scaling `random()` is a poor substitute: it is not cryptographically seeded.

## Method 2 — skip the spreadsheet in Node 22.13.1

The cleaner fix is to stop routing credentials through Excel at all. Import JSON straight into your password manager or seed the accounts via API.

```javascript
import { randomInt } from "node:crypto";
import { writeFileSync } from "node:fs";

const ALPHA = "ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz23456789!@#$%^&*";

function makePassword(length = 16) {
  return Array.from({ length }, () => ALPHA[randomInt(ALPHA.length)]).join("");
}

const users = Array.from({ length: 40 }, (_, i) => ({
  user: `student${i + 1}`,
  password: makePassword(),
}));

writeFileSync("passwords.json", JSON.stringify(users, null, 2));
console.log(users[0]); // { user: 'student1', password: 'gT4!mQ...' }
```

I dropped `O`, `0`, `l`, `1`, `I` from the alphabet. People had been copying these by hand off a projector, and two accounts got locked from a zero-versus-capital-O mix-up. `randomInt` is unbiased; `randomBytes(n).toString("base64url")` is another solid option when you do not need composition rules.

Run with `node --version` showing `v22.13.1`. On Node 18 the ESM import still works, but pin your version anyway — crypto APIs have shifted before.

## Method 3 — generate in the browser

For five or ten accounts I do not write a script. I open [a free online password generator](https://utilvy.com/en/tools/password-generator/) and set length and symbols directly. It runs client-side, so nothing is posted to a server.

The tricky part is the handoff. I copy one password at a time into the manager, never into a spreadsheet. If I absolutely must share a file, I paste into a cell that is already formatted as Text, then verify by reading the value back.

When a teammate sends me a batch and swears it is correct, I use [this browser-based tool](https://utilvy.com/en/tools/password-generator/) to regenerate a comparable string and eyeball the shape — length, symbol count, prefix — which usually exposes the mangled row in seconds.

## Three traps worth knowing

**A leading `=` becomes `#NAME?`.** Excel evaluates any cell starting with `=`, `+`, `-`, or `@`. The fix is quoting plus a leading apostrophe in the raw CSV (`'=abc...`) when you cannot control import settings.

**Long digit strings turn scientific.** A 16-digit password opened as `4.837291057364815E+15`. Saving that file writes the rounded number, so the original is gone. Keep at least one letter in the alphabet, or preformat the column as Text before opening.

**A trailing `=` gets trimmed.** Base64-style passwords often end in `=` or `==`. Some import flows strip padding. That changes the string silently. Check the last character after every round-trip.

## The short version

| Method | Where it helps | Main risk |
| --- | --- | --- |
| Python `csv` + `QUOTE_ALL` + BOM | Exporting batches for Excel | Formula prefixes, numeric coercion |
| Node `randomInt` → JSON | Seeding accounts directly | Trimming during copy/paste |
| Browser generator | A handful of one-off accounts | Manual handoff errors |

Randomness is the easy part now. The last mile — file formats, spreadsheet quirks, copy/paste — is where my passwords actually broke.

More free browser-based utilities at [utilvy.com](https://utilvy.com)