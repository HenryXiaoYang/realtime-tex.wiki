# Build Your Own Editor

rtex isn't tied to VS Code. If you are writing an editor, a web app or a script, you can use the same engine. This page gets you to a first live update. It assumes you can program a little; the example is in Python.

## The idea

Your program and rtex have a simple conversation:

1. You **open** a project.
2. You tell rtex about each **edit**: which file, where, and the new text.
3. rtex answers with **events**: "this paragraph now looks like this", or "here are the new pages".
4. You **draw** what you get.

rtex does the LaTeX part. Your program does the drawing.

## A first live update

You need `rtex` on your search path (see [Command Line](https://github.com/HenryXiaoYang/realtime-tex/wiki/Command-Line)), Python 3, and the `my-first-latex` folder from [Getting Started](https://github.com/HenryXiaoYang/realtime-tex/wiki/Getting-Started). Save this next to that folder as `live.py`:

```python
import json, subprocess

rtex = subprocess.Popen(
    ["rtex", "serve", "--project", "my-first-latex"],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE, text=True, encoding="utf-8",
)

def send(**command):
    rtex.stdin.write(json.dumps(command) + "\n")
    rtex.stdin.flush()

def wait_for(done):
    for line in rtex.stdout:
        message = json.loads(line)
        if done(message):
            return message
    raise SystemExit("rtex stopped")

# 1. Wait until the engine is ready and the first pages are there. They come in any order.
ready = pages = False
while not (ready and pages):
    m = wait_for(lambda m: m.get("event") in ("EngineState", "LayoutUpdate"))
    ready = ready or m.get("state") == "Ready"
    pages = pages or m["event"] == "LayoutUpdate"

# 2. Insert a word, as if the user had typed it. Positions count bytes, not characters.
source = open("my-first-latex/main.tex", "rb").read()
position = source.index(b"live document")
send(cmd="edit", path="main.tex", start=position, end=position, text="very ")

# 3. Receive that paragraph, typeset again.
update = wait_for(lambda m: m.get("event") == "ParagraphUpdate")
print("status:", update["status"])
print("lines: ", len(update["dl"]["lines"]))
print("time:  ", update["timing"])

send(cmd="quit")
```

Run it with `python3 live.py`. The output looks like this:

```
status: ok
lines:  1
time:   {'total_us': 686, 'tex_us': 471, 'traverse_us': 108, 'pack_us': 0}
```

That is one paragraph typeset in 686 microseconds, or about 0.7 ms. The file on disk didn't change: rtex works on its own copy of the text, so unsaved edits work too.

## What you get back

These two events do most of the work:

| Event | When | What to do |
|---|---|---|
| `ParagraphUpdate` | Right after an edit | Replace what you drew for that paragraph |
| `LayoutUpdate` | When a full compile is done | Replace the pages that changed |

Not every edit gets a `ParagraphUpdate`. If an edit has to wait for the full compile, you get `BackgroundScheduled` with the reasons instead. A real program should handle both, and should keep reading: an event can arrive at any time.

The drawing itself comes as a **display list**: which letter, from which font file, at which position. For a page with something a display list can't describe, such as a TikZ drawing, you also get a PDF to draw it from.

## Choose how to connect

| Way | Choose it if |
|---|---|
| `rtex serve` (JSON over standard input and output, as above) | You want to start quickly, in any language |
| The Rust crate `rtex-core` | Your program is written in Rust |
| The C library (`include/rtex.h`) | Your language can call C: C++, Swift, Zig and many others |

## Before you build something big

- **The interface can still change.** rtex is at version 0.0.x. Stay on one version, and read the [changelog](https://github.com/HenryXiaoYang/realtime-tex/blob/main/CHANGELOG.md) before you update.
- **LaTeX documents can run code.** If you open documents from other people, for example on a server, run rtex inside a container or another sandbox.

## Next steps

- [Embedding guide](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/embedding.md): every call, event and setting.
- [Display list format](https://github.com/HenryXiaoYang/realtime-tex/blob/main/docs/display-list.md): how to draw what you receive.
- [The VS Code extension's source](https://github.com/HenryXiaoYang/realtime-tex-vsc-plugin): a complete, working example.
