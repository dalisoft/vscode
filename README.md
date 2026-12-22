# Editor and terminal recovery after visibility restoration

[VS Code PR #340836](https://github.com/microsoft/vscode/pull/340836) · [Before](https://github.com/dalisoft/vscode/tree/d19e782fa050993a037531feea18469b8f91c067) · [After](https://github.com/dalisoft/vscode/tree/b9887ca4d39f1fbc2cb074939766cd425d6357e4)

These are Chromium screenshots of separate VS Code test fixtures on macOS 15.8.5. Both use synthetic content. The test deliberately clears the canvas while leaving the document or terminal buffer intact. It dispatches a visibility event in a visible document. It does not reproduce a physical sleep, a Spaces transition, or a simultaneous failure in the desktop app.

| Surface after the visibility event | Before | After |
| --- | --- | --- |
| Editor | ![Editor remained blank](before-editor-restore.png) | ![Editor text restored](after-editor-restore.png) |
| Terminal | ![Terminal remained blank](before-terminal-restore.png) | ![Terminal text restored](after-terminal-restore.png) |

The initial frames match between builds. The cleared frames also match. Before the fix both restored captures still match their cleared frames. After the fix each restored PNG matches its initial PNG byte for byte. [SHA-256 checksums](SHA256SUMS) cover all 12 captures.

## What the tests exercise

- [Editor change](https://github.com/dalisoft/vscode/commit/c8d0819d9d490a9ec550e7923cbe5ad3f665448c) uses the existing forced presentation path. The capture test clears the real WebGPU surface and makes the first restore call return false once, simulating an unavailable surface. The next animation frame retries once. An idle document needs no keystroke to recover, and a persistently unavailable surface cannot start an endless retry loop.
- [Terminal change](https://github.com/dalisoft/vscode/commit/b9887ca4d39f1fbc2cb074939766cd425d6357e4) refreshes all rows of an attached WebGL terminal on return to visible. The capture test uses the real xterm WebGL addon and clears its color buffer. The listener follows the renderer across window moves and is disposed with it. The refresh preserves the glyph atlas. Related report [#311614](https://github.com/microsoft/vscode/issues/311614) and alternative [#328542](https://github.com/microsoft/vscode/pull/328542) cover similar symptoms.

## Reproduction

Use separate clean checkouts at the revisions above. Install the repository dependencies and Chromium headless shell. Place the [capture patch](capture.patch) beside the checkout and create a sibling `evidence` directory. Apply the patch only for the two capture tests. It enables GPU access in the test launcher and replaces the terminal fixture's mock addon importer. Use isolated test profiles.

The run used Node 24.24.0 and Chromium headless shell 149.0.7827.55 on Apple silicon. The editor-view 0.0.8 WASM digest matched the installed VS Code 1.151.1 binary (`d7d3eba21c95910ef2065c04d2801ba4f07cd6f27c44973e5f0679e67c55d86d`).

```sh
mkdir -p ../evidence node_modules/@vscode/editor-view
npm pack @vscode/editor-view@0.0.8 --pack-destination ..
tar -xzf ../vscode-editor-view-0.0.8.tgz -C node_modules/@vscode/editor-view --strip-components=1
git apply ../capture.patch
node build/next/index.ts transpile
# Set CAPTURE=after for the second checkout.
CAPTURE=before node test/unit/browser/index.js --browser chromium \
  --runGlob 'vs/{editor/test/browser/viewParts/editorViewGpu/editorViewGpu,workbench/contrib/terminal/test/browser/xterm/xtermTerminal}.test.js' \
  --grep 'capture .* surface'
git apply -R ../capture.patch
```

Compare the resulting files within the same run. Fonts and GPU backends can change pixels across machines. Capture dimensions are 760 × 240 CSS pixels. Screenshots were taken 150 ms after each step.

Separately, the unpatched fixtures with GPU-enabled Chromium passed 153 tests with two skips across the editor GPU, editor-view and XtermTerminal suites. Client type checking, targeted Oxlint and whitespace checks passed. These tests do not measure performance or GPU memory. Codex assisted with implementation and validation.
