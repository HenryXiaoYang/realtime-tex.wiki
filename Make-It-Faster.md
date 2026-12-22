# Make It Faster

Realtime TeX is fast without any tuning. If your document feels slow, try these in order.

## 1. Check your fonts

Fonts make the biggest difference. If your document loads `fontspec` and sets a font, add `Renderer=Basic`:

```latex
\usepackage{fontspec}
\setmainfont{TeX Gyre Pagella}[Renderer=Basic]
```

In our measurements, an 11-line paragraph took 8.8 ms without it and 2.2 ms with it.

This is right for languages written in Latin, Greek or Cyrillic letters. **Don't add it for Arabic, Hindi and other scripts whose letters change shape**: they need the normal setting. They still update live, a little more slowly.

If your document doesn't use `fontspec`, there is nothing to do here.

## 2. Finish the preamble first

The preamble is everything above `\begin{document}`. Each time you change it, the engine has to start again, which takes a second or two. Change settings in one go, then write.

## 3. Split very long paragraphs

The time depends on the length of the paragraph you are in, not on the length of the document. A one-line paragraph takes about half a millisecond and a ten-line one about two, in a 10-page paper and in a 300-page book alike.

## 4. Leave finished drawings alone

TikZ drawings are slow to make. Realtime TeX remembers the ones that didn't change and reuses them, so only the drawing you are working on costs time.

## 5. Work on one chapter

If the full compile of a long book is slow, right-click in a chapter and choose **Realtime TeX: Preview This File Only**. Only that chapter is compiled.

---

Curious about the numbers? The [benchmarks](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/benchmarks.md) list every measurement and how to repeat it.
