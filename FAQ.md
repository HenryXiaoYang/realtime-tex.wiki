# FAQ

## About Realtime TeX

### Is it free?
Yes. It is open source under the MIT licence.

### Do I need the internet?
Only to install it and to get updates. Your documents are compiled on your own computer.

### How is it different from Overleaf?
Overleaf runs in the browser, and several people can edit together. Realtime TeX runs on your computer and shows changes as you type instead of after a recompile. It has no shared editing. You can open an Overleaf project with it: download the source from Overleaf, unzip it, and open the folder in VS Code.

### How is it different from Typst?
Typst is a different language, so a LaTeX document has to be rewritten for it. Realtime TeX works with LaTeX documents and packages. There is a [speed comparison](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/benchmarks.md#compared-with-typst-and-overleaf).

### Is it ready for real work?
It works and is tested on every change, but it is young (version 0.0.x), so expect some rough edges. Your `.tex` files stay ordinary LaTeX files that every other LaTeX tool can open. You can stop using it at any time and lose nothing.

## My documents

### Will my document work?
It has to compile with **LuaLaTeX**. Documents written for pdfLaTeX often do, sometimes with small changes. Documents that need pdfLaTeX or XeLaTeX itself won't work.

The quickest way to find out is to open the preview. If LuaLaTeX has a problem with something, the error list names it.

### Does it work for slides (Beamer)?
Yes, but not as you type. Slides change after you pause, with the full compile.

### Can I write in Chinese, Japanese or Korean?
Yes. For Chinese, start your document with a `ctex` class such as `\documentclass{ctexart}`. The minimal TeX Live that the extension installs includes it.

### Is the exported PDF the same as a normal one?
Yes. **Export PDF** runs a normal, clean LuaLaTeX build. The project [compares the two automatically](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/correctness.md).

### Does it change my files?
No. It reads your project and works in a separate folder of its own. The exceptions are the PDF you ask it to export and, while you use **Preview This File Only** on a chapter, a small hidden file called `.rtex-preview.tex`.

### Can I open documents from people I don't trust?
Be careful. A LaTeX document can run code on your computer while it compiles, and Realtime TeX doesn't block that. This is a property of LuaLaTeX, not only of this tool. Open files from strangers in a virtual machine or a container.

## Using it

### Can I use it with LaTeX Workshop?
You can have both installed. They are separate extensions, each with its own preview, so check which preview button you are clicking. Realtime TeX's is a page with a yellow lightning bolt. Settings from LaTeX Workshop's build recipes don't carry over.

### Can I use it without VS Code?
Editors based on VS Code (Cursor, VSCodium) work. Otherwise there is a [command line tool](https://github.com/HenryXiaoYang/realtime-tex/wiki/Command-Line), and developers can [add rtex to another editor](https://github.com/HenryXiaoYang/realtime-tex/wiki/Build-Your-Own-Editor).

### Where do the temporary files go?
Into VS Code's own storage folder, not into your project. To move them, for example to another drive, change the **Build Dir** setting.

### How do I update it?
VS Code updates the extension. The engine checks once a day and asks before updating. To update it now, open the Command Palette (**Ctrl+Shift+P**, or **Cmd+Shift+P** on a Mac) and run **Realtime TeX: Update rtex Engine**.
