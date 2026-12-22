# What Updates Live

Most of what you type shows up on the page immediately. Some changes take a moment longer, because they can affect the whole document.

**The short version:** a change that stays inside one paragraph is live. A change that can move other things waits for the full compile, which starts by itself when you pause.

## Live, as you type

- Ordinary text, including **bold**, *italics* and colours
- Math, both inside a line and on its own line
- Lists
- Headings
- What is inside a figure or table, and its caption
- Theorems and proofs, quotations, code listings
- References and citations (`\ref`, `\cite`)
- Commands you defined yourself, in most cases

## A moment later

| You change | Why it waits |
|---|---|
| The preamble (packages, settings, your own commands) | It can affect every page, so the engine starts again with the new settings |
| Page breaks | Everything after a break may move |
| Where a figure or table lands | LaTeX decides that after filling the page |
| The table of contents, the bibliography, the index | They are collected from the whole document |
| Numbers of new references | LaTeX needs a full compile to count them |
| Footnote text and margin notes | They are placed when the page is built. The footnote mark itself is live |
| Text inside a `tcolorbox`, or in several columns (`multicols`) | The lines are arranged by the box or the columns, not by the paragraph |
| Slides made with `beamer` | A slide is built as a whole, not paragraph by paragraph |
| Anything in a `standalone` document | The page is cut to fit its content, so any change can resize it |

How long is a moment? After the first compile, usually a fraction of a second for a short document and a few seconds for a long one.

## Things that look odd but are normal

- **You add a line and the text below doesn't move yet.** Your paragraph is right already. The rest of the page moves with the next full compile.
- **A new reference shows `??`.** The number appears after the next full compile.
- **A new paragraph sits slightly too high or too low.** Its position is an estimate until the next full compile.
- **A drawing page says *from PDF*.** Drawings such as TikZ are shown from the compiled PDF. You can still edit the text on that page live.

## Is the live result the real thing?

Yes. It is made by the same program, LuaLaTeX, and it isn't an approximation of the paragraph. When Realtime TeX can't be sure that a live result would be exact, it doesn't guess: it waits for the full compile. The project [checks this automatically](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/correctness.md) by comparing live results with normal LuaLaTeX output, down to the position of every letter.

## Want it faster?

See [Make It Faster](https://github.com/HenryXiaoYang/realtime-tex/wiki/Make-It-Faster). For the complete list, with every environment and package, see the [live editing reference](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/live-editing.md).
