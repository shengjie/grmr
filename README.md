# Grmr

Tiny native macOS grammar fixer for French and English, powered by a small local Ollama model (`qwen2.5:1.5b`, ~1 GB in memory). The app itself is a single AppKit window (~85 MB RSS), no Electron, no server.

## Build & run

```sh
ollama pull qwen2.5:1.5b   # once
./build.sh                 # needs only Xcode Command Line Tools (swiftc)
open build/Grmr.app        # or: cp -R build/Grmr.app /Applications/
```

Ollama must be running (`ollama serve` or the Ollama app).

## Usage

- Type or paste into the top box. 500 ms after you stop typing, the corrected text appears in the bottom box and is copied to the clipboard.
- When the input box regains focus (switching back to the app, clicking or tabbing into it), all its text is selected: type to replace it, or Cmd+C to copy it.
- Click the output box to copy it again.

## Config

Env vars, read at launch. `open` doesn't forward them, so start the binary directly, e.g. `GRMR_MODEL=qwen2.5:3b build/Grmr.app/Contents/MacOS/Grmr`.

| Var | Default |
| --- | --- |
| `GRMR_MODEL` | `qwen2.5:1.5b` |
| `OLLAMA_HOST` | `http://127.0.0.1:11434` |
