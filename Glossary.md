# Glossary

Words you will meet in this wiki, in plain language.

| Word | What it means |
|---|---|
| **Command Palette** | The search box in VS Code that runs any command. Open it with **Ctrl+Shift+P** (**Cmd+Shift+P** on a Mac) |
| **Compile** | Turn LaTeX source text into finished pages |
| **Extension** | An add-on for VS Code. Realtime TeX is one |
| **Float** | A figure or table that LaTeX may move to where it fits best |
| **Full compile** | A normal LuaLaTeX run over the whole document, done in the background. The technical docs call it a *background pass* |
| **LaTeX** | A way to write documents as plain text with commands such as `\section{…}`, popular for papers, theses and math |
| **Live engine** | The part that typesets only the paragraph you are editing |
| **LuaLaTeX** | The program that turns your LaTeX text into pages. pdfLaTeX and XeLaTeX are its siblings. Realtime TeX needs LuaLaTeX |
| **Main file** | The file with `\documentclass` at the top. Chapter files are pulled in from there |
| **MiKTeX** | An alternative to TeX Live, mostly used on Windows. It downloads missing packages when they are needed |
| **Package** | An add-on for LaTeX, loaded with `\usepackage{…}` |
| **Preamble** | Everything above `\begin{document}`: settings, packages, your own commands |
| **rtex** | The engine behind Realtime TeX. This repository holds its code |
| **TeX Live** | The free collection of LaTeX programs and packages. It includes LuaLaTeX. On a Mac it is also called MacTeX |
| **TikZ** | A package for making drawings in LaTeX |

## Words from the technical docs

| Word | What it means |
|---|---|
| **Display list** | The engine's drawing instructions: this letter from this font, at this position |
| **Host** | The program that uses rtex and shows the result. The VS Code extension is a host |
| **Layout** | The complete set of pages from one full compile |
| **Unit** | A piece of the document that is typeset as a whole: a paragraph, a list, a heading, a table |
