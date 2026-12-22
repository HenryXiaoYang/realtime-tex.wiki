# Troubleshooting

**Try this first.** Press **Ctrl+Shift+P** (**Cmd+Shift+P** on a Mac), type `Realtime TeX: Check Setup` and press Enter. It tests everything Realtime TeX needs. Select any line marked with an error to fix it.

If that doesn't help, find your problem below.

- [Installing](#installing)
- [The preview shows an error](#the-preview-shows-an-error)
- [The preview works, but something is off](#the-preview-works-but-something-is-off)
- [Still stuck?](#still-stuck)

## Installing

### "LuaLaTeX was not found"

Realtime TeX needs LuaLaTeX, which comes with TeX Live.

- **You don't have TeX Live:** run **Check Setup**, select the **LuaLaTeX** line and choose **Install a minimal TeX Live 2026 for rtex**.
- **You do have it:** do the same, but choose **I have TeX Live — choose its bin folder…** and pick the folder that contains `lualatex`. It is usually one of these:

| System | Folder |
|---|---|
| Windows, TeX Live | `C:\texlive\2026\bin\windows` |
| Windows, MiKTeX | `C:\Users\<you>\AppData\Local\Programs\MiKTeX\miktex\bin\x64` |
| Mac | `/Library/TeX/texbin` |
| Linux | `/usr/local/texlive/2026/bin/x86_64-linux` |

If you installed TeX Live while VS Code was open, restart VS Code first.

### The TeX Live install fails or is very slow

It downloads about 1 GB from a server in the United States, so a slow connection to it is the usual cause. You have three options:

1. **Try again.** It continues with what is still missing.
2. **Install the full TeX Live** from [tug.org](https://tug.org/texlive/), which can pick a server near you. Then point Realtime TeX at it, as described above.
3. **On Windows, use [MiKTeX](https://miktex.org/download)**. It is a smaller download and fetches packages when they are needed. In the MiKTeX Console, turn on automatic installation of missing packages.

On Windows, the minimal install also needs [Git for Windows](https://git-scm.com/download/win).

### "Install rtex" fails

The engine is downloaded from GitHub. Check that you can open the [releases page](https://github.com/HenryXiaoYang/realtime-tex/releases) in your browser, then click **Retry**.

If your network blocks GitHub downloads, get the file for your system in another way, unpack it, and run **Realtime TeX: Locate rtex Binary…** from the Command Palette. The program is `rtex` (`rtex.exe` on Windows) in the `bin` folder. Leave the other folders next to it, because it needs them.

## The preview shows an error

### "The document produced no pages"

LaTeX stopped before it finished a page. Click **Show Problems** and fix the **first** error in the list. Later ones are often caused by it. The usual suspects:

- a missing `}` or `\end{…}`
- a misspelled command
- a package that isn't installed (next section)
- a document written for pdfLaTeX or XeLaTeX ([more about that](https://github.com/HenryXiaoYang/realtime-tex/wiki/FAQ#will-my-document-work))

### "File `xyz.sty' not found"

Your document uses a package that isn't installed. The minimal TeX Live has the common ones only.

**The easy way:** install the full TeX Live from [tug.org](https://tug.org/texlive/) and point Realtime TeX at it (see [above](#lualatex-was-not-found)).

**The small way:** add the one package to the TeX Live you have. In a terminal:

```sh
tlmgr install xyz
```

Replace `xyz` with the package's name, for example `tcolorbox`. If the names of file and package differ, look the file up on [CTAN](https://ctan.org/).

The minimal TeX Live isn't on your terminal's search path, so go to its folder first. It is `globalStorage/henryxiaoyang.realtime-tex/texlive/build/texlive/bin/` plus a folder named after your system, inside:

| System | VS Code's user folder |
|---|---|
| Windows | `%APPDATA%\Code\User\` |
| Mac | `~/Library/Application Support/Code/User/` |
| Linux | `~/.config/Code/User/` |

From that folder, run `./tlmgr install xyz` (on Windows, `.\tlmgr.bat install xyz`). Then click **Recompile**.

### "Live typing is paused: the engine could not load the preamble"

Something above `\begin{document}` has an error. The message names it. Fix it and live typing comes back by itself.

### "The engine stopped"

Click **Restart**. If it happens again, update the engine with **Realtime TeX: Update rtex Engine**. If that doesn't help, please [report it](#still-stuck).

## The preview works, but something is off

### My change doesn't appear

Look at the label at the top left of the preview.

- **Updating layout…**: wait for it to finish. [Some changes](https://github.com/HenryXiaoYang/realtime-tex/wiki/What-Updates-Live#a-moment-later) need the full compile.
- **An error count**: there is a mistake near your cursor. The preview keeps the last good version of the paragraph until it is fixed. This is normal while you are halfway through typing a command.
- **Anything else**: click **Recompile**.

### It shows the wrong document, or asks for the main file

Run **Realtime TeX: Choose Main File…** and pick the file with `\documentclass`. Or put `% !TEX root = main.tex` on the first line of the chapter you are in.

### References show `??`

They are filled in by the next full compile. If they stay, check that the `\label` exists and is spelled the same way.

### An image didn't change after I replaced the file

This can happen with PDF images, and **Recompile** may not help ([known issue](https://github.com/HenryXiaoYang/realtime-tex-vsc-plugin/issues/55)). Close the preview and open it again.

### It feels slow

See [Make It Faster](https://github.com/HenryXiaoYang/realtime-tex/wiki/Make-It-Faster).

### It uses a lot of disk space

Temporary files go into VS Code's storage folder. Set **Build Dir** in the settings to put them on another drive.

## Still stuck?

[Open an issue](https://github.com/HenryXiaoYang/realtime-tex-vsc-plugin/issues/new). You can write in English or Chinese. These four things make it much easier to help:

1. What you did, and what you saw.
2. Your system (Windows, Mac or Linux).
3. The smallest document that shows the problem.
4. The log: run **Realtime TeX: Show Log** and copy the text.

Look through the log and the document before you post them. Issues are public, and the log contains folder names from your computer.
