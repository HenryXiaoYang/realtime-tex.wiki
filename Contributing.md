# Contributing

Help is welcome, and you don't have to write code to give it.

## Without writing code

- **Report a problem.** Say what you did, what you saw, and add the smallest document that shows it. If the preview or its buttons misbehave, [report it to the extension](https://github.com/HenryXiaoYang/realtime-tex-vsc-plugin/issues/new). If the typesetting is wrong or `rtex` itself fails, [report it to the engine](https://github.com/HenryXiaoYang/realtime-tex/issues/new). If you aren't sure, pick either one.
- **Tell us about your template.** A thesis or journal template that doesn't work is a useful report.
- **Improve this wiki.** If a page confused you, open an issue and say where you got lost.

You can write in English or Chinese.

## Setting up to change the code

There are two repositories:

| Repository | What is in it | Language |
|---|---|---|
| [realtime-tex](https://github.com/HenryXiaoYang/realtime-tex) | The engine | Rust, Lua and TeX |
| [realtime-tex-vsc-plugin](https://github.com/HenryXiaoYang/realtime-tex-vsc-plugin) | The VS Code extension | TypeScript |

For the engine you need Git and [Rust](https://rustup.rs). On Windows, run these commands in Git Bash:

```sh
git clone https://github.com/HenryXiaoYang/realtime-tex
cd realtime-tex
scripts/install-texlive.sh        # a small TeX Live, only inside this folder
source build/texlive.env          # repeat this in every new terminal
cargo build --release
```

The TeX Live step takes about 15 minutes. If you already have TeX Live, skip it and the `source` line, and set `RTEX_TEXLIVE_BIN` to the folder that contains `lualatex`.

Check that it works by making a 10-page test book and changing a sentence in it:

```sh
target/release/rtex gen-book --pages 10 --out build/fx/book-10
target/release/rtex edit --project build/fx/book-10 --find "Baseline export" --text " (edited)"
```

For the extension, see [Development](https://github.com/HenryXiaoYang/realtime-tex-vsc-plugin#development) in its README.

## Before you open a pull request

```sh
cargo fmt --all
cargo clippy --workspace --all-targets --release -- -D warnings
cargo test --workspace --release
```

Tests that need LuaLaTeX are skipped if it isn't found, so make sure it is.

Start commit messages with the kind of change: `fix:`, `feat:`, `docs:` or `test:`. If your change affects what the engine produces, the [development guide](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/development.md) explains the extra checks.

## Finding your way around

- [How It Works](https://github.com/HenryXiaoYang/realtime-tex/wiki/How-It-Works): the idea in five minutes.
- [How rtex works, in full](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/how-it-works.md): ends with a table that says which file does what.
- [Development guide](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/development.md): tests, automated checks, releases, debugging.
- [Engine protocol](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/engine-protocol.md): how rtex talks to LuaTeX.
