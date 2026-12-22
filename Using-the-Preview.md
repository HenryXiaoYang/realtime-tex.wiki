# Using the Preview

![VS Code with LaTeX source on the left and the live preview on the right](https://raw.githubusercontent.com/HenryXiaoYang/realtime-tex-vsc-plugin/main/docs/screenshot.png)

Your text is on the left and the finished page is on the right. This page explains everything else on the screen.

## The status label

The small label at the top left of the preview tells you what is going on.

| It says | It means | What to do |
|---|---|---|
| **Starting…** | Realtime TeX is loading your document's settings | Wait a few seconds |
| **Typesetting…** | The first full compile is running | Wait. From then on it updates as you type |
| **Live · 0.8 ms** | The paragraph you just changed was redrawn that fast | Keep typing |
| **Updating layout…** | A full compile is running, to settle page breaks and references | Keep typing |
| **Up to date** | The preview matches your document | Nothing |
| **2 errors** | LaTeX found mistakes in your text | Click it to see the list |
| **Not settled** | References or page numbers still changed after several compiles | Click it to see why |
| **Compile failed** | LaTeX could not make any pages. You still see the last good ones | Click it, then fix the first error in the list |

## The coloured bars

A thin bar next to the line numbers shows how each part of your text updates:

- **Solid green:** updates live, as you type.
- **Dotted amber:** waits a moment for the full compile. Hover over the bar to see why, if you have just edited there.

Amber is not an error. [What Updates Live](https://github.com/HenryXiaoYang/realtime-tex/wiki/What-Updates-Live) explains the difference.

## Moving between text and page

| To do this | Do this |
|---|---|
| Find your place on the page | Look for the blinking caret in the preview. It follows your cursor while **Follow cursor** is on |
| Go from the page to the text | Double-click a word in the preview |
| Go from the text to the page | Press **Ctrl+Alt+J** (**Cmd+Alt+J** on a Mac) |
| Follow a link or a table of contents entry | Click it. Your mouse's back button takes you back |
| Zoom | Hold **Ctrl** and turn the mouse wheel, or use the buttons at the top |

## The buttons

| Button | What it does |
|---|---|
| **− / +** and **Fit width** | Change the zoom |
| **Follow cursor** | Turns automatic scrolling on or off |
| **Recompile** | Starts a full compile now instead of waiting |
| **Export PDF** | Saves the finished PDF next to your main file |

In a narrow panel the buttons shrink to icons. Hover over one to see its name.

## Documents with several files

A thesis is often split into a main file and one file per chapter. Open any of them and press the preview shortcut. Realtime TeX finds the main file by itself.

If it can't tell which file is the main one, it asks. You can also answer in advance by putting this on the first line of a chapter file:

```latex
% !TEX root = main.tex
```

To look at a single chapter without the rest, right-click in it and choose **Realtime TeX: Preview This File Only**.

## Seeing every command

Press **Ctrl+Shift+P** (**Cmd+Shift+P** on a Mac) to open VS Code's **Command Palette**, then type `Realtime TeX`. Every command is listed there.

## Settings worth knowing

Open **File → Preferences → Settings** (**Code → Settings → Settings** on a Mac) and search for `realtime tex`. The defaults suit most people. These are the ones people change most:

| Setting | What it changes |
|---|---|
| **Preview: Editor Group** | Which side the preview opens on |
| **Preview: Invert In Dark Theme** | Dark pages when VS Code uses a dark theme |
| **Export Path** | Where **Export PDF** saves the file |
| **Main File** | The main file, if it isn't found by itself |
| **Texlive Bin** | The folder with `lualatex`, if TeX Live isn't found by itself |

The [extension's README](https://github.com/HenryXiaoYang/realtime-tex-vsc-plugin#settings) lists all of them.
