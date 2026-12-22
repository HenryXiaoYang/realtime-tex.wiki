# How It Works

You don't need this page to use Realtime TeX. It is for anyone who wonders how LaTeX can suddenly be this fast.

## The problem

LaTeX was made to build a document from start to finish. Change one word in chapter 7, and it typesets chapters 1 to 6 again before it gets there. For a long document, that takes seconds for each change.

But most changes are small. If you fix a typo, one paragraph changes and the other 99 pages stay as they were.

## The idea

Realtime TeX does two jobs side by side:

```
                   ┌─▶  live engine    ─▶  the paragraph you are in    in milliseconds
 you type a key  ──┤
                   └─▶  full compile   ─▶  all the pages               when you pause
```

**The live engine** is a LuaLaTeX that has already read your preamble and is waiting. It gets one paragraph, typesets it and sends back the finished lines.

**The full compile** is a normal run over the whole document in the background. It takes care of what needs the big picture: page breaks, the place of figures, the table of contents, reference numbers.

The preview shows the pages from the last full compile and draws your freshly typeset paragraph on top. When the next full compile is done, its pages replace them.

## How can one paragraph be right on its own?

A paragraph's look depends on more than its words: the font, the width of the page, the current section number and so on. During each full compile, Realtime TeX notes these settings for every paragraph. The live engine puts them back before it typesets yours, so it gets the same lines that a full run would.

If a paragraph uses a command Realtime TeX doesn't know, it first does a test: it typesets the old version of the paragraph and compares it with the page. If they are identical, the paragraph goes live. If not, it waits for the full compile. That is where the green and amber bars in the editor come from.

## Is LaTeX itself changed?

No. It is the ordinary LuaLaTeX from TeX Live, used in a different way.

The idea comes from Clemens Lode's paper [*Real-Time LuaTeX: Recompiling Large Documents in 1 ms*](https://www.tug.org/tug2026/preprints/lode-realtime.pdf) (TUG 2026).

## Going deeper

- [How rtex works, in full](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/how-it-works.md): how paragraphs are found, checked and placed, and where the code is.
- [How we know the output is right](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/correctness.md)
- [Benchmarks](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/benchmarks.md)
