# Command Line

*You don't need this page if you use VS Code.* It is for people who are comfortable in a terminal and want to run `rtex` directly.

## Install it

You need LuaLaTeX (from [TeX Live](https://tug.org/texlive/)) and an rtex download from the [latest release](https://github.com/HenryXiaoYang/realtime-tex/releases/latest):

| System | File |
|---|---|
| Windows | `rtex-x86_64-pc-windows-msvc.zip` |
| Mac with Apple silicon (M1 or newer) | `rtex-aarch64-apple-darwin.tar.gz` |
| Mac with an Intel processor | `rtex-x86_64-apple-darwin.tar.gz` |
| Linux on a PC | `rtex-x86_64-unknown-linux-gnu.tar.gz` |
| Linux on ARM | `rtex-aarch64-unknown-linux-gnu.tar.gz` |

Unpack it anywhere. On Linux, for example:

```sh
curl -L https://github.com/HenryXiaoYang/realtime-tex/releases/latest/download/rtex-x86_64-unknown-linux-gnu.tar.gz | tar -xz
cd rtex-*/
bin/rtex doctor
```

`rtex doctor` checks that rtex finds its own files and your LuaLaTeX. If LuaLaTeX isn't on your search path, set `RTEX_TEXLIVE_BIN` to the folder that contains it.

Keep the `bin` and `share` folders together. rtex looks for its support files next to the program.

## Make a PDF

```sh
bin/rtex export --project path/to/folder --main main.tex --out main.pdf
```

This runs LuaLaTeX as many times as the document needs, and the bibliography tools too.

## Try one live edit

```sh
bin/rtex edit --project path/to/folder --find "some words" --text " and more"
```

This opens the document, adds `and more` after the first `some words`, and prints what the live engine sent back. Your text files are not changed. rtex keeps its working files in a new `build/rtex` folder inside the project, which you can delete.

## Check a document

```sh
bin/rtex verify --project path/to/folder
```

This typesets every paragraph live and compares the result with a normal LuaLaTeX run.

## Next steps

- `rtex serve` keeps a document open and takes edits from another program. See [Build Your Own Editor](https://github.com/HenryXiaoYang/realtime-tex/wiki/Build-Your-Own-Editor).
- To build rtex from its source code, see [Contributing](https://github.com/HenryXiaoYang/realtime-tex/wiki/Contributing).
- All commands are listed in the [development guide](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/development.md#fixtures-and-the-rtex-command).
