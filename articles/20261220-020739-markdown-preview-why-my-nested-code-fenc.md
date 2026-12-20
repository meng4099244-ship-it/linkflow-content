# Markdown Preview: Why My Nested Code Fences Broke the Render (Python 3.11 & Node 22)

I was writing a five-minute guide for a new teammate: how to print a line in Python. Trivial stuff. The one twist was that the guide was about Markdown itself, so I wanted to show the Python snippet *inside* a fenced Markdown block.

So I nested fences. Outer triple backticks, inner triple backticks. I pasted the whole thing into a live preview and the page came out wrong. The code block stopped after one line. A lone ``` sat below it as its own paragraph. The rest of my sentence followed, unformatted.

That little bug ate an afternoon. Here is what actually happens, and the three ways I fixed it.

## The input that breaks

This is what I wrote:

~~~~text
Here is how to print:

```markdown
```python
print("hi")
```
```

After the example.
~~~~

The parser reads the first ``` as "open a fence" and the very next ``` as "close it." It never treats the inner python line as content. CommonMark is blunt about this rule: a fenced code block ends at the first closing fence of the same length or longer. The inner fence is three backticks, so it closes the outer one immediately, right there above `print("hi")`.

I did not believe it until I ran it through a parser and saw the HTML. My eyes had assumed the outer fence stayed open until the last ```. The spec does not care what I assumed.

## Method 1: Python 3.11.2 with python-markdown 3.11.2

I reproduce things in Python first. It is where I can see the exact HTML, not a rendered guess. Install the pieces:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install markdown==3.11.2
```

Then a script you can run as-is:

~~~~python
import markdown

src = """Here is how to print:

````markdown
```python
print("hi")
```
````

After the example."""

html = markdown.markdown(src, extensions=["fenced_code"])
print(html)
~~~~

The trick is the outer fence: four backticks. CommonMark says a closing fence must be at least as long as the opening one. Three backticks inside no longer close a four-backtick block, so the inner example survives as literal text.

Real output from that exact script:

~~~~html
<p>Here is how to print:</p>
<pre><code class="language-markdown">```python
print(&quot;hi&quot;)
```
</code></pre>
<p>After the example.</p>
~~~~

The inner block is intact and "After the example." is back to being a normal paragraph. That is the result I wanted. Note the `&quot;`. The quotes are escaped inside the code block, which is correct and will render as `"hi"` in the browser.

## Method 2: Node 22 with marked 12.0.2

Our docs site runs on Node, so I had to confirm the same trick there. Assume a modern Node, I used v22.22.3:

```bash
npm install marked@12.0.2
```

~~~~js
import { marked } from 'marked';

const src = [
  'Here is how to print:',
  '',
  '````markdown',
  '```python',
  'print("hi")',
  '```',
  '````',
  '',
  'After the example.'
].join('\n');

console.log(marked.parse(src));
~~~~

Same four-backtick outer fence, same clean output. What surprised me was the broken input. marked 12.0.2 does not emit a stray paragraph the way Python-Markdown does. It swallows "After the example." into a second code block:

~~~~html
<pre><code>
After the example.
</code></pre>
~~~~

Two parsers, two different wrong answers for the same bad input. Python-Markdown leaks the stray closer as a paragraph; marked turns the following text into code. That matters when a preview looks fine on your laptop but the build renders something else entirely.

## Method 3: paste it into a browser tool

Most days I do not want a virtualenv or a `node_modules` folder at all. I want to check a snippet, see the HTML, and move on. For that I paste into [a free browser-based Markdown preview](https://utilvy.com/en/tools/markdown-preview/). It renders live, so the fence snaps the moment I change three backticks to four. No install, no build step, and my text never leaves the tab.

I also reach for [this online Markdown editor](https://utilvy.com/en/tools/markdown-preview/) when I am drafting on a machine that is not mine. The copyable HTML is handy for dropping a block into a CMS field that only accepts HTML, the same problem that pushed me into this whole nested-fence mess in the first place.

## Three traps I hit

**1. Forgetting the extension.** Plain `markdown.markdown(src)` with no `extensions=["fenced_code"]` gives you this instead of a code block:

~~~~html
<p><code>python
print("hi")</code></p>
~~~~

No `<pre>`, no syntax class. If your output looks like that, the extension is missing, not the fence. I once spent twenty minutes shortening fences before I noticed the import line was the culprit.

**2. The two parsers disagree on bad input.** As shown above, Python-Markdown leaks the stray closer as `<p>```</p>`; marked swallows the following text into code. Test in the same renderer you deploy with. The [CommonMark spec on fenced code blocks](https://spec.commonmark.org/0.31.2/#fenced-code-blocks) gives the rule both are following, including the "same length or longer" detail that solves this.

**3. The outer language tag wins.** In the fixed output the class is `language-markdown`, taken from the four-backtick fence. The inner ```python stays literal text. Highlighting targets Markdown, not Python. That is correct for a docs page, but do not expect nested syntax highlighting. If you want it, render the inner snippet separately. A tilde fence works too (`~~~` outside, backticks inside) and sidesteps the backtick-counting entirely. The [MDN reference on the code element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/code) is a good sanity check on what the browser actually does with these tags.

## Quick comparison

| Approach | Best for | Gotcha |
|---|---|---|
| python-markdown 3.11.2 | Server-side docs, CI builds | Must enable `fenced_code` |
| marked 12.0.2 | Node sites, dev servers | Fails differently on broken fences |
| Browser preview | Quick checks, no setup | Manual copy of final HTML |

Nesting fences is a length game, not a parsing mystery. Make the outer fence longer than anything inside it, or switch to tildes. That is the whole fix.

More free browser-based utilities at utilvy.com