# Getting Started

By the end of this page you will have a small LaTeX document open with a live preview next to it. You don't need to know LaTeX yet, and you don't need to use a terminal.

**How long it takes:** a few minutes if TeX Live is already on your computer. If not, allow about 15 more minutes for a download of about 1 GB, which runs by itself.

## 1. Install VS Code

Realtime TeX is an extension for **Visual Studio Code**, a free text editor. If you don't have it, [download it here](https://code.visualstudio.com/) and install it like any other program.

Cursor, VSCodium and other editors based on VS Code work too. They get the extension from [Open VSX](https://open-vsx.org/extension/henryxiaoyang/realtime-tex).

## 2. Install the extension

1. Open VS Code.
2. Click the **Extensions** icon in the bar on the left (four small squares).
3. Search for `realtime tex`.
4. Click **Install** on the one named **Realtime TeX**.

<img src="https://raw.githubusercontent.com/HenryXiaoYang/realtime-tex-vsc-plugin/main/docs/marketplace.png" alt="Realtime TeX in the Extensions view of VS Code, with its Install button" width="362">

## 3. Make a document

1. Create an empty folder anywhere, for example `my-first-latex`.
2. In VS Code, choose **File → Open Folder…** and pick it. If VS Code asks whether you trust the authors, answer yes, since the folder is your own.
3. Choose **File → New File…**, name it `main.tex`, and save it in that folder.
4. Paste this into it and save:

```latex
\documentclass{article}
\usepackage{amsmath}

\begin{document}

\section{Hello}

This is my first live document. Change this sentence and watch the page.

Here is some math: $a^2 + b^2 = c^2$.

\begin{itemize}
  \item Lists update as you type.
  \item So do equations, tables and headings.
\end{itemize}

\end{document}
```

The part above `\begin{document}` is called the **preamble**. It holds the settings. Your text goes between `\begin{document}` and `\end{document}`.

## 4. Open the preview

With `main.tex` open, do one of these:

- click the **preview icon** at the top right of the editor (a page with a yellow lightning bolt), or
- press **Ctrl+Alt+V** (**Cmd+Alt+V** on a Mac).

A panel opens beside your text.

## 5. Let it install what is missing

The first time, the preview may ask for two things.

**rtex, the engine.** Click **Install rtex**. It is a download of a few MB.

**LuaLaTeX, the program that turns LaTeX into pages.** It is part of a free package called TeX Live. If it isn't found, a message with a **Fix…** button appears. Click it and choose:

| Choose this | If |
|---|---|
| **I have TeX Live — choose its bin folder…** | you already installed TeX Live or MacTeX |
| **Install a minimal TeX Live 2026 for rtex** | you have never used LaTeX. It takes about 15 minutes and 1 GB, and needs no administrator password |
| **Download TeX Live from tug.org** | you want the full version with every package (several GB). Choose this if you use a university or journal template |

> **On Windows**, the minimal install also needs [Git for Windows](https://git-scm.com/download/win). Install that first, with its default options.

You can come back to this step whenever you like. Press **Ctrl+Shift+P** (**Cmd+Shift+P** on a Mac), type `Realtime TeX: Check Setup` and press Enter. It lists what is ready and offers a fix for anything that isn't.

## 6. Start typing

The first time a document opens, the whole of it is compiled once. The label at the top left of the preview says **Typesetting…** while that happens.

When your page appears, change a word in the first paragraph. The page follows, and the label shows something like **Live · 0.8 ms**, the time that paragraph took.

## 7. Save it as a PDF

Click **Export PDF** at the top right of the preview, or press **Ctrl+Alt+E** (**Cmd+Alt+E** on a Mac). You will find `main.pdf` next to `main.tex`.

## Where to go next

- **[Using the Preview](https://github.com/HenryXiaoYang/realtime-tex/wiki/Using-the-Preview)** shows how to jump between the page and your text, and how to read the coloured bars beside the line numbers.
- **[Troubleshooting](https://github.com/HenryXiaoYang/realtime-tex/wiki/Troubleshooting)** helps if one of these steps didn't work.
- New to LaTeX? [Learn LaTeX](https://www.learnlatex.org/) is a free course for beginners.
