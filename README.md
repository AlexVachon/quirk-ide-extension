# extension

Write extensions for [Quirk IDE](https://github.com/AlexVachon/quirk-ide) in
[Quirk](https://github.com/AlexVachon/quirk). An extension is a program the
IDE runs. It talks JSON-RPC over stdin / stdout, the way a language server
does. It can:

- add commands, which show up in the palette and can have keys;
- hear what happens: a file opened, saved, closed or edited, the selection,
  git;
- ask the IDE to do things: open a file, read or edit its text, show a diff,
  run a program in a terminal tab, ask for a line of text or a pick from a
  list.

```quirk
use extension

ext := extension.Extension()

ext.command("hello.say", fn(args) {
    name := ext.ask("Your name?")
    if name != null { ext.message("Hello, " + name + "!") }
})

ext.on("editor/saved", fn(p) { ext.log("saved " + String(p["path"])) })

ext.run()
```

## The manifest: extension.toml

The IDE looks for extensions in two places:

- `~/.quirk-ide/extensions/<folder>` for every project. Extensions
  installed from the library go here too.
- the open folder's `.quirk-ide/extensions/<folder>` for that project only.
  If both have one with the same name, the project's wins.

```toml
name = "hello"                       # its id (settings: "extensions.hello.*")
display_name = "Hello"
version = "0.1.0"
description = "Says hello"
main = "main.qk"                     # run as `quirk run main.qk` in this folder
# command = ["python3", "ext.py"]    # or any program, instead of main
# where = "workspace"                # run where the folder is (its WSL distro)
publisher = "you"                    # optional: shown on its page and in the list
icon = "icon.png"                    # optional: its picture there (PNG, relative to this folder); none: a letter tile
repository = "github.com/you/quirk-ide-hello"   # optional: where it comes from
categories = ["Snippets"]            # optional: chips on its page

[[commands]]
id = "hello.say"
title = "Hello: Say Hello"
keys = "Ctrl+Alt+H"                  # optional
when = "editor"                      # optional: where the keys work
menu = "editor/title"                # optional: also a button at the right end of the editor tabs' row (or a list of places, below)
icon = "icon.png"                    # the button's image (PNG, relative to this folder); none: the title's first letter
opens = "hello.view"                 # optional: the view it opens — run while the extension starts, its tab is split beside the file at once ("Starting Hello...") and becomes the view when it opens it (closed if it doesn't)

[[commands]]
id = "hello.fix"
title = "Hello: Fix It"
menu = ["editor/quickfix", "problems/context"]   # for a problem: run with it as `args` (below)

[[settings]]                         # optional: listed on its page (FEATURES); read as ext.settings["greeting"]
key = "greeting"                     # the setting: "extensions.hello.greeting"
type = "string"                      # string, bool, number
default = "hi"
description = "What it says"
```

A command's `menu` places:

| Place | Where | `args` |
|---|---|---|
| `"editor/title"` | a button at the right end of the editor tabs' row | `null` |
| `"editor/quickfix"` | the lightbulb's menu (Ctrl+.) on a line with a problem | the problem (the line's first error, else its first problem) |
| `"problems/context"` | a problem's right-click in Problems | that problem |

A problem is `{path, line, col, message, severity}`: `line` and `col` from
0, `severity` `"error"`, `"warning"` or `"note"`.

An extension can also bring languages and snippets: files the IDE reads,
in the same formats as its own (`assets/languages/*.toml`, VS Code's
snippets JSON). With only these, there's nothing to run (no `main`):

```toml
name = "go"
display_name = "Go"
version = "0.1.0"
languages = ["languages/go.toml"]    # colours, comments, a language server, F5... (the IDE's README: Languages)
snippets = ["snippets/go.json"]      # <language>.json: that language's
```

Its languages win over the IDE's built-in ones, and lose to the user's own
(`~/.quirk-ide/languages`, the folder's `.quirk-ide/languages`). Turned off,
they go.

If the extension isn't running when one of its commands is run, the IDE
starts it first. The EXTENSIONS view (Ctrl+Shift+X) lists the installed
extensions and the library's. Click one for its page: its README, its
CHANGELOG and what it brings (FEATURES). From there you can install it,
update it, turn it on or off, uninstall it, restart it, open its log (its
OUTPUT channel, which also gets its stderr) or open its manifest. After
adding an extension by hand or changing a manifest, run
**Extensions: Restart All Extensions**.

### The library

The library is a git repo with an `index.toml`, by default
[AlexVachon/quirk-ide-extensions](https://github.com/AlexVachon/quirk-ide-extensions).
The setting `extensions.gallery` names it. To publish an extension:

1. Put it in its own repo, with `extension.toml` at the top.
2. Tag each release `vX.Y.Z`, matching `version`. The library offers the
   newest tag. The IDE checks for updates every 6 hours and installs them,
   unless that extension's **Auto Update** or the setting
   `extensions.autoUpdate` is off.
3. Add it to the index's `index.toml` (that repo's README says how).

**⋯ → Install from Git URL…** installs any repo, e.g.
`github.com/you/repo@v1.2.0`. If the extension's `quirk.toml` has
`[deps]`, the IDE runs `quirk install` in it before its first start.

In the IDE, **Extensions: New Extension...** writes a new one to start
from (a language, commands, or both). [examples/hello](examples/hello) is a complete extension. Copy the folder into
`~/.quirk-ide/extensions` to try it.

## API

`Extension()` is the extension's side of the IDE.

The fields set at initialize are `folder` (the IDE's open folder), `path`
(the extension's own folder), `ide_version` and `settings` (the user's
`extensions.<name>.*` settings, without the prefix) and `environment` (the
folder's chosen environments; see `env()`). `on_start()` is called
once they're known. `on_stop()` is called when the IDE stops it (shutdown,
exit, or stdin closed), for clean-up of its own.

Lines and columns count from 0.

| | |
|---|---|
| `command(id, run)` | `run(args)` for command `id`; what it returns is the command's result |
| `on(method, handler)` | `handler(params)` when the IDE says `method` happened (below) |
| `every(ms, action)` | `action()` every `ms` milliseconds while it runs |
| `run()` | serve the IDE until it says exit, or stdin closes |
| `message(text)` | a line in the IDE's status bar |
| `log(text)` | a line in the extension's OUTPUT channel |
| `env(extra={})` | the variables to run a program with so it uses the folder's chosen environments (Select Interpreter / Select Environment: `.venv`'s python, a Quirk venv's quirk): their variables (`VIRTUAL_ENV`, `QUIRK_HOME`), their `bin` folders before `PATH`, then `extra`. `{}` (plus `extra`) when none is chosen. Pass it to `process.spawn(..., env=ext.env())` |
| `open(path, line=-1, col=0)` | open `path` in a tab, focused, at that place |
| `current()` | the file shown: `{path, line, col, start, end, text, dirty}` (`text`: what's selected), or null |
| `editors()` | the open files: `[{path, dirty, current}]` |
| `text(path)` | the text of `path`: the editor's, unsaved changes included, else the file's |
| `edit(path, start, end, text)` | replace `[start, end)` (`[line, col]` each) with `text`, as one undo step |
| `save(path)` | save `path`'s editor |
| `run_command(id)` | run one of the IDE's commands (`"save_all"`…) |
| `ask(prompt, value="")` | a line of text, or null if cancelled |
| `pick(placeholder, items)` | an item's index (`items`: labels, or `[label, detail]`), or -1 if cancelled |
| `terminal(title, command, cwd="", env={})` | run `command` in a terminal tab of its own |
| `problems(path="")` | the Problems: `{path, line, col, severity, message}`; `""` returns every file's |
| `diff(title, left, right)` | two texts side by side in a diff tab |
| `review(title, path, left, right, on_done)` | propose a change: a diff tab with Accept and Reject, the right side editable. Doesn't wait: `on_done(accepted, text)` once the user decides; Ctrl+S on it also accepts. Nothing is written for you |
| `close_diff(title)`, `close_diffs()` | close diff tabs (a review closed this way is rejected) |
| `request_later(method, params, on_answer)` | a request that doesn't wait: `on_answer(result, error)` |
| `view_open(id, title, beside=true)` | a tab of the extension's own (a chat, a form): `beside` opens it to the right of the current file, as VS Code's Open to the Side; open already: shown |
| `view_set(id, root)` | what the view shows: a tree of nodes (below) |
| `view_patch(id, key, props=null, children=null, append=null)` | change the node `key`: `props` merged in, `children` replaced, `append` added after them |
| `view_value(id, key)` | the text in the view's input `key` now |
| `view_close(id)` | close the view's tab |
| `on_view(id, handler)` | `handler({key, event, value})` for what happens in the view: `"click"` (a button), `"submit"` (an input: Enter), `"closed"` (its tab) |

Every request waits for the IDE's answer. Anything the IDE sends meanwhile is
still handled. A request throws a `RuntimeError` when the IDE answers with an
error.

### Events

These are the `method` names you pass to `on`:

| method | params |
|---|---|
| `editor/opened`, `editor/saved`, `editor/closed` | `{path}` |
| `editor/changed` | `{path}`, sent once typing pauses (500 ms) |
| `editor/selection` | `{path, start, end, text}`, sent once the cursor rests (300 ms) |
| `folder/changed` | `{folder}` |
| `git/changed` | `{}` |
| `environment/changed` | `{path, vars}`: another environment was chosen. `environment` (and so `env()`) is already the new one; restart what you run with it |

### Views

A view's nodes are maps with a `kind` and, to patch them or to tell their
events apart, a `key`. The IDE lays them out by the tab's width (text wraps):

| kind | fields |
|---|---|
| `column`, `row` | `children`, `spacing`, `padding`, `expand`, `width` (that wide: a side panel); a row's `align: "end"` puts its children at its right, `"center"` in its middle; `valign: "top"`: its children at its top, not lined up on its middle; `stack_below: 760`: narrower than that, its children go one under the other; a row's `wrap: true`: each child at its own width, onto the next line when it doesn't fit (chips) |
| `scroll` | `children`; `follow`: kept at the bottom as it grows (a transcript) |
| `text` | `text` (or `spans: [{text, color, weight, size, link}]`), `color`, `weight`, `size` (in pixels: a title); `lines: 1`: on one line, cut with "…"; a span's `link` (a URL or a file) is opened when clicked |
| `markdown` | `text`: headings (bigger by level), paragraphs, lists, `` `code` ``, `**bold**`, `*italic*`, `[links](url)` (opened when clicked), `![pictures](file.png)`, fenced code blocks, tables (GitHub's: `| a | b |`, `|---|:-:|`; a grid, the header bold, wide columns wrapped); `base`: the folder relative links and pictures are in (pictures on the web are left out) |
| `box` | `child` or `children`, `background` (`"none"`: no fill), `border`, `radius`, `padding`; `align: "end"`: as wide as its content, at the right (a chat bubble); `click: true` (and a `key`): clicked like a button, `tooltip` (the buttons in it get their own clicks); `width`: that wide (a tile), `height`: at least that tall, its content in the middle |
| `button` | `text` or `spans`, `icon` (an image's path, or VS Code's `{"light": path, "dark": path}`: the one for the theme — `light` is drawn on a light background, so make it dark), `tooltip`, `style`: `"primary"`, `"ghost"` or `"tab"` (`selected: true`: underlined) |
| `input` | `placeholder`, `text`, `lines` (its height); Enter sends `submit`, Shift+Enter is a new line; `completions: [[name, description]]`: typing `/` lists the names that match (Up / Down, Tab or Enter, a click); `mentions: true`: typing `@` lists the open folder's files (fuzzy), Tab or Enter puts `@path ` in; patched with `insert: "text"`, the text goes in at the cursor and the input is focused; `history: [text]` (oldest first): Up on its first line shows the one before, Down on its last the one after (past the newest, what was being typed), and what's sent is added; `changes: true`: each edit sends `change` with the text (a search box); `keys: ["shift+tab"]`: those keys send `key` with the key's name (`ctrl+`, `alt+`, `shift+`, `meta+` then the key) instead of acting in the box; `pictures: true`: Ctrl+V of a picture (a screenshot; the clipboard without text) sends `picture` with the PNG in base64 — the extension's own copy, wherever it runs (needs Quirk 7.138.0 under the IDE); `toolbar`: a node (a row) in the input's frame, under the text; `header`: one over the text, a line under it, shown while it has children (pictures attached: a row with `wrap`) |
| `spacer` | `size` (`expand`: the room left in a row) |
| `image` | `icon` (a PNG's path, or `{"light": path, "dark": path}`), `size`: its width and height; `fit: "cover"`: the picture's middle cut square, `size` wide (a thumbnail); `fit: "contain"`: the whole picture at its own size, smaller to fit the width and `height` |
| `toggle` | a switch: `key`, `value` (true / false), `tooltip`; clicked, sends `change` with `"true"` or `"false"` and is drawn so at once |
| `slider` | `key`, `steps` (how many stops, dotted on its track), `value` (the stop it's at, from 0), `width`; clicked or dragged, sends `change` with the stop (`"0"`, `"1"`...) |
| `diff` | `lines: [[sign, text]]`: a change, in the code font — `"+"` added (on green), `"-"` removed (on red), `" "` kept |

Colours are `"#rrggbb"` or the theme's: `text`, `muted`, `accent`, `error`,
`warning`, `success`, `surface`, `border`.

```quirk
ext.view_open("demo", "Demo")
ext.view_set("demo", {"kind": "column", "children": [
    {"kind": "scroll", "key": "log", "follow": true, "children": []},
    {"kind": "input", "key": "say", "placeholder": "Say something"}]})
ext.on_view("demo", fn(e) {
    if e["event"] == "submit" { ext.view_patch("demo", "log", append=[{"kind": "markdown", "text": String(e["value"])}]) }
})
```

### The protocol

You can write an extension in any language. Messages use LSP framing:
`Content-Length: n\r\n\r\n` followed by the JSON body.

The IDE sends these requests:

- `initialize`: `{folder, path, ide_version, settings}`. Answer with
  `{commands: [...]}`.
- `command/run`: `{id, args}`.
- `shutdown`.

It also sends the `exit` notification, plus the events above.

The extension can send these requests, each named after one of the calls in
the API table:

- `editor/open`, `editor/current`, `editor/list`, `editor/text`,
  `editor/edit`, `editor/save`;
- `commands/run`;
- `input/ask`, `input/pick`;
- `input/menu` `{view, key, items}`: a menu under the button `key` of
  view `view` (at the mouse if it isn't shown), as wide as it, above it
  when there's no room below; `items` are `{text, detail, checked,
  enabled}` (`detail` a dimmer second line, `checked` a ✓) or `"-"`.
  Answered with the index picked, -1 when it's closed without one.
  Ask with `ext.request_later("input/menu", ...)`; an older IDE (before
  Quirk 7.139.0) answers with an error: fall back to `input/pick`;
- `view/popover` `{view, key, root, id, width}`: a panel of nodes
  (`root`) over view `view`, above its node `key` (an input: its frame;
  a button) and as wide as it (`width` at least), below it when there's
  no room above — VS Code's model picker. Its nodes' events are the
  view's; Escape or a click outside closes it and sends `closed` on `id`
  (default `"popover"`). Sent again while it's open: its nodes replaced.
  `center: true`: in the middle of the view instead, as wide as its nodes
  (at most the view's), the window dimmed and a × at its corner — a
  picture's preview (`{"kind": "image", "icon": path, "fit": "contain"}`).
  A root `column` whose first child is an `input`: a search box at its
  top, typed in while it's open (its `change` / `submit` events, as the
  view's inputs; sent again, it keeps what was typed), and `height`: the
  rest scrolled past that many pixels — a list to pick from under a
  button (the chat's past conversations). A popover for a `button`
  closes when that button is clicked again. It stays inside the view,
  its right edge at the button's when there's no room on the right.
  `view/popover_close` `{view}` closes it (nothing sent). An IDE before
  Quirk IDE's popovers answers with an error;
- `terminal/open`;
- `problems/list`;
- `diff/show`, `diff/review` (answered `{accepted, text}` once the user
  decides), `diff/close`, `diff/close_all`.
- `view/open`, `view/value`.

It can also send the notifications `ide/message`, `ide/log`, `view/set`,
`view/patch` and `view/close`; the IDE sends `view/event` back.
[tests/fake_extension.py](https://github.com/AlexVachon/quirk-ide/blob/main/tests/fake_extension.py)
in the IDE is a Python example.

## Testing

`capture(sent)` sends the extension's messages into the `sent` list instead
of stdout. `handle(message)` gives it one message as if the IDE had sent it.
See [tests/extension_test.qk](tests/extension_test.qk).
