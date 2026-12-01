# Tool platform

Tools are asynchronous capabilities registered by name. Each declares a
manifest, and the model sees a JSON Schema taken from that manifest, while the
implementation receives the raw JSON argument string and decides how to
validate it.

## Tool contract

```rust
#[async_trait]
pub trait Tool: Send + Sync {
    fn manifest(&self) -> ToolManifest;
    async fn execute(&self, input: &str) -> Result<ToolResult>;

    // Defaults, read back from the manifest:
    fn name(&self) -> &str;
}
```

`ToolResult` contains `success`, `output`, and an optional `error`.
`as_agent_message()` converts it into the text placed in a `role: "tool"`
message. A Rust error from `execute` is converted into a failed `ToolResult` by
the agent runner, so one bad tool does not terminate the agent task.

`ToolRegistry` stores the tool and its manifest in a `HashMap`. It supports
registration, lookup by name, iteration, the validated manifests, and
`specs()`, which generates the model-facing tool specifications (T1).

## Tool manifests

Every tool implements `manifest()`; there is no default, so a tool without one
does not compile. A `ToolManifest` carries:

| Field | Meaning |
| --- | --- |
| `name` | The name a model call uses; it must equal `Tool::name`. |
| `version` | A `major.minor.patch` declaration version (`CORE_VERSION` for the built-in tools). |
| `description` | The model-facing description, sent with the tool specification. |
| `summary` | The one line the prompt's tool guide shows for this tool; hand-written, at most `MAX_SUMMARY_CHARS` (200). |
| `schema` | A `Schema`: `Fn` for a built-in tool's function, or `Owned` for a schema received in an external handshake. |
| `actions` | The action table for a tool that dispatches on `action`: one row per action with its required and optional arguments. `None` for a single-shape tool. A core tool whose schema declares an `action` enum must declare one. |
| `risk` | At least one of `read`, `mutate`, `input`, `execute`, `network`, `system`. |
| `capabilities` | The OS capabilities the tool needs, from the D3 vocabulary: `input`, `screenshot`, `accessibility`. |
| `source` | `core` for the tools in this binary; `external` for a handshake tool, which must be named `ext.<server>.<tool>`. |

The registry validates each manifest when the tool registers and panics with one
message on a programmer error: an empty name, a version that is not
`major.minor.patch`, an empty or oversized description or summary, a schema that
is not an object schema, a `required` entry that `properties` does not declare,
an action table that misses a declared action, names an argument the schema
does not carry, or leaves a property no action accepts, a core schema that is
not closed, or no risk class. `register` also refuses a manifest whose name disagrees with
the tool, a duplicate name, an external tool outside the `ext.` namespace, and a
core tool that squats it.

## Availability

A desktop tool that cannot work is registered but not offered: `Tool::is_available`
is probed once (a loopback connect for `browser`, the bridge script and display
session for `accessibility`, `NIRI_SOCKET` or a GNOME session for `window`), the
registry drops it from `specs()` and from `get()`, so a stale call fails closed,
and the per-turn capability line names it with its reason. Its manifest, policy
row and conformance checks stay in place, so a gated tool is never invisible to
the checks. The probe is cached for the process; starting the automation browser
after Hyusk needs a restart, which the prompt's capability line states.

## Action arguments

A tool that dispatches on `action` declares a `ToolAction` row per action:
`required` are the arguments it cannot run without, `optional` the ones it reads
when present. The table is one declaration the model-facing text, the gate, and
the docs agree on.

The model sees each action with the arguments it requires, rendered from the
table into the schema's `action` description. The pointer to `help` is stated
once in the prompt's tool guide rather than repeated in every schema, which is
what keeps the payload inside its budget. `action: "help"` returns the same
table as text for every action; it performs nothing, the gate answers it before
the tool is entered, and it is free for a core tool (an external tool keeps its
always-ask row). `ToolManifest::action_hint` and `help_text` both read the
table, so neither can describe a different set of actions from the one that
runs. `tools::registry::SPEC_PAYLOAD_BUDGET_BYTES` caps the whole spec set at
20 KiB; the payload test fails with the largest contributor named.

`ToolManifest::argument_error` is the gate: it runs once in `execute_tool`
before the call is dispatched, so a call missing a required argument, naming an
action outside the table, or carrying a key the action does not accept fails
with one message naming the action and what it does accept — with no side
effect and without spending a model round trip. A single-shape tool is checked
the same way against its schema's properties, so `additionalProperties: false`
is enforced rather than merely declared.

Every core schema sets `additionalProperties: false`, and a table that misses a
declared action, names an argument the schema does not carry, or leaves a
declared property that no action accepts fails at registration. An external
tool declares no table and may keep an open schema: the host validates it
against the schema the server sent (T2).

`ToolRegistry::conformance()` runs the set-level checks at startup and in the
tests: every registered tool needs an approval policy row, and a tool that
declares the `input` capability must declare input paths in that row, exactly
when the capability is present (D6). The per-action decisions stay in
`src/tools/safety.rs`; a risk class cannot express "this command stays inside
the project root".

A tool can self-test its declaration in its own tests with
`manifest().conformance()`.

## Model-facing contract

Every request carries two generated payloads beside the conversation: the
`tools` array and the system prompt (`messages[0]`). Neither is hand-written for
the wire. Both are generated from declarations the registry validates, so a
manifest or policy change reaches the model on the next turn.

### What is sent

The `tools` array is `ToolRegistry::specs()`: one `{"type": "function", ...}`
entry per **offered** tool, in name order. Each entry is generated from the
manifest - `name`, `description`, and the schema built from the action table,
with the table's argument hints written into the `action` description. A tool
that is registered but unavailable is omitted (see
[Availability](#availability)).

The system prompt is assembled in this order:

| Block | Source |
| --- | --- |
| Voice, tool-use, browser, delegation, and memory instructions | static text in `prompts.rs` |
| Approval and confirmation guidance | `tools::safety::approval_guidance()`, one row per policy entry |
| Linux desktop guidance | static text in `prompts.rs` |
| Window navigation advice | `desktop::Session::capabilities()`, generated per session |
| Blind-spot guidance | static text in `prompts.rs` |
| "Available tools" guide | each offered manifest's `summary`, in name order, plus the `help` pointer |
| User profile and service style | `HYUSK_USER_*` variables, or the defaults |
| Response protocol | static JSON envelope |
| System context | date/time, OS, distribution, kernel, and host (`system_info`) |
| Standing preferences | `memory::preferences_for_prompt()` |
| Remembered context | `memory::context_for(query, 12)` |
| Approval status and vision note | runtime state for this turn |
| Desktop observation and capability line | `window::desktop_context()` and `capabilities::line()` |

The approval, vision, and desktop blocks are appended per turn; the rest is
rebuilt for each turn from the current declarations, the clock, and the
retrieved memories. The tool specs are rebuilt per turn too
(`Agent::handle` calls `build_tool_specs`), so an MCP server removed from the
configuration stops being offered without a restart; adding one still needs a
restart.

### Measured baseline

Measured on the default Linux build on 2026-12-01: 13 registered core tools,
12 offered because the browser's CDP probe failed, 82 actions declared across
the 13 (73 across the offered 12).

| Measure | Value |
| --- | --- |
| Spec payload, all 13 tools | 19,736 B (about 4.9k tokens at 4 bytes/token) |
| Spec payload, offered 12 | 18,318 B |
| Budget (`SPEC_PAYLOAD_BUDGET_BYTES`) | 20,480 B (20 KiB) |
| Headroom, full set | 744 B |
| Largest single spec | `computer`, 4,674 B |
| System prompt | 17,170 B (about 4.3k tokens), including 1,142 B of tool guide |

The prompt figure includes the machine-dependent system context (date, host,
distribution) and profile, so it varies between machines and days. The spec
figures are deterministic from the manifests. Both are paid on every request:
the tools array is resent on every model round, and the prompt is rebuilt every
turn. `HYUSK_MEMORY_PROMPT_TOKENS` bounds only the remembered-context block.

To re-measure, sum `serde_json::to_string(spec).len()` over
`ToolRegistry::specs()` (or over every manifest for the full set), and take the
length of the `Message::system` text for the prompt. The budget test is
`the_spec_payload_stays_within_its_budget`; it fails with the largest
contributor named. The budget is a ceiling, not a target: a tool that pushes
the total close to it is a review problem even while the test is green.

### Cost rules

- A `summary` is paid in the prompt guide on every turn, and a `description` in
  the spec on every round. Keep both short and non-repeating.
- Action argument hints are generated from the action table. Do not repeat them
  in prose; the guide states the `help` pointer once for the same reason.
- A new tool must keep the budget test green and the conformance walk passing.
  Re-run both after adding an action, a property, or a description.
- The prompt is rebuilt per turn, so a new static block is also paid per turn;
  the per-turn blocks are the only ones that need freshness.

## Computer

`ComputerTool` controls the local desktop without going through a shell. It is
implemented in `src/tools/computer.rs` with a Linux portal backend in
`src/tools/portal.rs`.

On Linux Wayland it uses the XDG RemoteDesktop portal. The first input action
opens a permission dialog; approval is persisted for the rest of the process.
Relative pointer motion and keyboard keysyms are used because a
RemoteDesktop-only session has no PipeWire stream for absolute motion. The tool
seeds a pointer position from the XWayland pointer query when available and
tracks it, so `mouse_move` can still accept absolute coordinates.

On X11 and Wayland compositors with virtual keyboard/pointer protocols, the
native `enigo` backend is used.

The tool records what the OS last reported about input and screen capture, with
the backend that reported it, in a process-local capability record. When the
RemoteDesktop portal refuses input, a screenshot backend is refused, or the
native backend cannot deliver synthetic input, the `computer` and
`accessibility` tools return a capability error instead of running, and the
runner turns that into a tool result rather than an approval card. An `unknown`
state still allows the attempt, so the first try can prompt as before. The
record is shown as one `capabilities: …` line in the per-turn desktop context
and as the `Desktop capabilities` check in `desktop_doctor`; it is never
persisted.

Typing and key input are classified two ways: by the focused window, and by what
the key does.

The focused window decides first. When the focused application is a terminal,
`type_text`, `key_press`, and `key_combo` could run a shell command, so the call
asks for confirmation and the card names the terminal. If the focus cannot be
read the call also asks, which fails closed. The terminal list is built in
(`kitty`, `alacritty`, `gnome-terminal`, `org.gnome.Console`, `foot`, `wezterm`,
`xterm`, `konsole`, and others) and can be extended with `HYUSK_TERMINAL_APPS`, a
comma-separated list of application names as the session reports them.

Outside a terminal, every key belongs to one of three classes (D5):

| Class | Keys | Decision |
| --- | --- | --- |
| Navigation | Arrows, Home, End, Page Up/Down, Tab, Escape, Space, Print Screen, Caps Lock, the modifier keys, and F1-F12 except F4 | Free everywhere. |
| Editing | Delete, Backspace, Insert | Free in an editor, a browser field, or a chat window, and asks in a file manager, where it deletes a file; the card names the application. A modified editing key (ctrl+delete) is a bulk delete and always asks. |
| Commit | Enter/Return, F4, and any shortcut containing one (ctrl+enter, alt+F4) | Asks everywhere, because a commit is not something the agent can undo. |

A single character is text input rather than a key class, so it follows the
focused-window rule above. The file-manager list is built in (`nautilus`,
`org.gnome.Nautilus`, `dolphin`, `org.kde.dolphin`, `thunar`, `nemo`, `caja`,
`pcmanfm`, `krusader`, and others); a terminal is not listed because it already
asks for every key. Ctrl+q and ctrl+w close a window or a document, so they
always ask. "Allow for this turn" is keyed by the `computer` action, so one
approval covers the rest of the turn's key presses; driving a TUI therefore
needs one approval rather than one per keystroke.

Typing is one capability with several paths, and every path is decided by the
same rule (D6). `computer type_text`, `accessibility set_text`, and any future
text-entry action ask when the focused application is a terminal or the focus
cannot be read, so a command cannot be typed into a terminal through one tool
while the equivalent `computer` call would ask. A tool declares its typing and
key actions in the policy table (`input_paths`), the runner reads the focus for
exactly those, and a test walks the table, so a new tool or path has to be
classified. The `browser` tool's `fill` and `press_key` are a separate class:
they always ask, because that profile can submit forms (D2), which is stricter
than the shared rule and never weaker.

```json
{ "action": "status" }
{ "action": "screenshot", "include_cursor": false }
{ "action": "app_state", "max_depth": 5, "max_nodes": 300 }
{ "action": "screenshot", "region": { "x": 0, "y": 0, "width": 640, "height": 360 } }
{ "action": "ocr", "path": "/tmp/shot.png" }
{ "action": "mouse_move", "x": 640, "y": 360 }
{ "action": "mouse_move", "x": 40, "y": -20, "relative": true }
{ "action": "mouse_click", "button": "right", "x": 640, "y": 360, "count": 2 }
{ "action": "mouse_drag", "from": { "x": 10, "y": 10 }, "to": { "x": 300, "y": 300 } }
{ "action": "scroll", "axis": "vertical", "amount": -3 }
{ "action": "type_text", "text": "hello world" }
{ "action": "key_press", "key": "enter" }
{ "action": "key_combo", "keys": ["ctrl", "shift", "t"] }
{ "action": "wait", "milliseconds": 500 }
```

| Action | Required input | Notes |
| --- | --- | --- |
| `status` | none | Reports session type, input connection, display size, pointer location when the backend exposes it, and configured screenshot backends. |
| `screens` | none | Reports primary display size and, once a portal session exists, the portal stream position/size. |
| `cursor` | none | Returns the current pointer position when the backend exposes it. |
| `find_text` | `text` | OCRs the screen (or a supplied `path`) and returns center coordinates for matching words. |
| `click_text` | `text` | Finds matching OCR text and clicks its center. Optional `button`, `path`, `region`. |
| `batch` | `steps` | Runs up to 50 computer actions in order and stops at the first failure. Use this to reduce model round-trips. |
| `clipboard_set` | `text` | Replaces the clipboard using `wl-copy` on Wayland, or `xclip`/`xsel` on X11. |
| `clipboard_get` | none | Returns the current clipboard text. |
| `clipboard_clear` | none | Clears the clipboard. |
| `open_url` | `url` | Opens an `http`, `https`, or `file` URL with `xdg-open`. |
| `focus_window` | `title` | Best-effort window focus through `hyprctl`, `wmctrl`, or `xdotool`. Under niri or GNOME use the `window` tool instead; this action has no generic API there and returns a clear failure. |
| `screenshot` | none | Optional `region` and `include_cursor`. With `MODEL_VISION=1`, the image is attached to the next model turn automatically; `inline_image` only matters for text-only models. |
| `app_state` | none | Returns a bounded AT-SPI tree for the active window plus a desktop screenshot. Reports each result separately, including truncation/failure. The observations are sequential; the image is not cropped to the active window. |
| `ocr` | none | Optional `path`; when omitted, captures a screenshot first. Requires `tesseract`. |
| `mouse_move` | `x`, `y` | Absolute by default; set `relative: true` for offsets. Negative absolute coordinates are rejected. |
| `mouse_click` | none | Optional `button`, `x`, `y`, and `count`. |
| `mouse_drag` | `from`, `to` | Optional `button`. Both points are absolute. |
| `scroll` | `amount` | Optional `axis`, `x`, and `y`. Positive scrolls down/right. |
| `type_text` | `text` | Unicode text through the input backend. |
| `key_press` | `key` | A single character or a named key such as `enter`, `escape`, `ctrl`, `f1`, or `numpad7`. |
| `key_combo` | `keys` | Ordered key names, for example `["ctrl", "l"]`. Modifiers are pressed first and released in reverse order. |
| `wait` | none | Optional `milliseconds`, default 1000, maximum 30000. |

Coordinates are global screen pixels with the origin at the top-left.
Screenshots are written with mode `0600` into the private runtime directory
(`$XDG_RUNTIME_DIR/hyusk`, mode `0700`; see `src/paths.rs`), which falls back to
the system temporary directory only when the runtime directory is unavailable.
A screenshot can show private windows, so another local account must not be able
to read it. Screenshot files are cleaned automatically: files older than
`HYUSK_SCREENSHOT_RETENTION_SECS` (default 900) are deleted, and at most
`HYUSK_SCREENSHOT_MAX_FILES` (default 30) are retained. The shared temporary
directory is swept too, so screenshots written there by an earlier version do
not accumulate.

When `MODEL_VISION=1`, the `screenshot` action emits an internal marker that
the agent runner converts into a multimodal user message with a
`data:image/png;base64,...` URL, regardless of `inline_image`. Vision-capable
models should inspect that image directly and only use `ocr` when the image is
unreadable. Set `MODEL_VISION=0` for text-only models; the tool then returns
only the path and `ocr` is the extraction path.

Screenshot capture tries available backends in order:

- Wayland: `grim`, GNOME Shell D-Bus, then the Screenshot portal.
- X11: ImageMagick `import`, then `scrot`.

Other session types report `unsupported`: Hyusk builds for Linux only (see
`src/main.rs`).

On GNOME Wayland, `grim` and the Shell screenshot interface normally fail; the
tool then calls the Screenshot portal, which may show an approval dialog. If the
dialog is denied, the tool reports every backend error instead of reporting
false success.

Pointer and keyboard injection is compositor-dependent. On Wayland the XDG
RemoteDesktop portal is tried first. If the portal is unavailable or the user
denies access, the tool falls back to `enigo`, but detects and rejects the
XWayland fallback because XTEST events are not delivered to native Wayland
applications. Native X11 and Wayland sessions with virtual-input support are
accepted.

Keyboard input uses Linux evdev keycodes through `NotifyKeyboardKeycode`, with
keysyms as a fallback for characters that have no evdev mapping. Keyboard
events follow the focused window, and the agent opens no window of its own, so
portal typing reaches the controlled application.

Absolute pointer movement uses the PipeWire stream from a combined ScreenCast
session, so `mouse_move` is not limited to relative deltas. The first action
opens the approval dialog; later actions reuse the session.

### Precision targeting

Vision models are unreliable at guessing exact pixel coordinates. Prefer the
OCR-backed targeting actions when the element has a visible label:

```json
{ "action": "find_text", "text": "Search" }
{ "action": "click_text", "text": "Search" }
{ "action": "cursor" }
```

`find_text` returns word centers derived from Tesseract bounding boxes, and
`click_text` clicks the first matching center directly. Use `screenshot` when
you need to see the layout or verify the result.

### Faster workflows

`batch` is the main speed feature. A single model tool call can open an app,
wait, and take a screenshot:

```json
{
  "action": "batch",
  "steps": [
    { "action": "open_url", "url": "https://web.whatsapp.com" },
    { "action": "wait", "milliseconds": 4000 },
    { "action": "screenshot" }
  ]
}
```

A WhatsApp Web message flow is typically:

1. `open_url` to `https://web.whatsapp.com`.
2. `wait` for the page and QR/login state.
3. `screenshot` + `ocr` to locate the search box, or use fixed coordinates once
   the layout is known.
4. `mouse_click` the search field, `type_text` the contact name, `key_press`
   `enter`.
5. `mouse_click` the message box, `type_text` the message, `key_press`
   `enter`.

Wrap steps 3-5 in `batch` when the coordinates are known. For VS Code, open the
folder with the `process` tool (`code /path/to/folder`), then use `focus_window`
and `key_combo` for editor shortcuts.

## Browser

`BrowserTool` drives a dedicated Brave/Chromium/Chrome profile over CDP instead
of screenshotting and clicking. It is registered only when the automation
profile and its debug port are configured; see
[Browser control](browser-control.md) for setup and limits.

```json
{ "action": "status" }
{ "action": "start" }
{ "action": "new_tab" }
{ "action": "tabs" }
{ "action": "read", "target_id": "tab-1" }
{ "action": "navigate", "target_id": "tab-1", "url": "https://example.com" }
{ "action": "click", "target_id": "tab-1", "selector": "#go" }
{ "action": "fill", "target_id": "tab-1", "selector": "#query", "text": "hello" }
{ "action": "press_key", "target_id": "tab-1", "key": "Enter" }
```

Actions are `status`, `start`, `new_tab`, `tabs`, `read`, `navigate`, `click`,
`fill`, and `press_key`. `read` returns the page text with interactive control
targets; navigation refuses `javascript:` URLs. Cross-origin iframes and
canvas-only UIs are not reachable this way, so fall back to `computer`.

`status`, `start`, `new_tab`, `tabs`, `read`, and `navigate` run freely;
`click`, `fill`, and `press_key` ask for confirmation, because the automation
profile can still submit forms, post comments, or buy something. The card names
the action, the target id, and the selector or text. "Allow for this turn"
covers later calls with the same mutation, so a multi-step flow needs one
approval, while a different mutation asks again. An action the policy does not
know asks rather than runs.

## Accessibility

`AccessibilityTool` drives GUI applications through Linux AT-SPI2. Rust spawns
`scripts/atspi_bridge.py` once and exchanges line-delimited JSON with it. This
is much faster than screenshots for apps that expose an accessible tree.

```json
{ "action": "active", "read": true }
{ "action": "apps" }
{ "action": "windows" }
{ "action": "find", "app": 3, "name": "Search", "role": "push button", "limit": 10 }
{ "action": "find", "text": "Sign in", "limit": 5 }
{ "action": "click", "path": [3, 0, 1, 2] }
{ "action": "focus", "name": "Search", "app": 3 }
{ "action": "set_text", "name": "Message", "role": "entry", "text": "hello" }
{ "action": "get_text", "path": [3, 0, 1, 4] }
{ "action": "read", "app": 3 }
{ "action": "tree", "app": 3, "max_depth": 4, "max_nodes": 2000 }
```

| Action | Input | Notes |
| --- | --- | --- |
| `active` | optional `read` | The focused app, window, and element; with `read` also the active window's visible text. Prefer this first to orient. |
| `apps` | none | Applications with indices, window titles, and an `active` flag. |
| `windows` | none | Every top-level window with title, bounds, `active` flag, and `path`. |
| `tree` | `app`, optional `max_depth`/`max_nodes` | Flat list of accessible nodes with `path`, role, name, bounds, states, actions. |
| `find` | `name`/`role`/`text`, optional `app`, `limit` | Matching nodes with exact `path` values. |
| `click` | `path` or `name`/`role`/`text` | Defaults only to `click`, `press`, or `toggle`; use explicit `action_name` for other actions. |
| `focus` | `path` or `name`/`role`/`text` | Grabs keyboard focus. |
| `set_text` | `path` or `name`/`role`/`text`, `text` | Sets editable text. |
| `get_text` | `path` or `name`/`role`/`text` | Reads text from a text interface. |
| `read` | `app` or `path` | Dumps visible text as labelled lines (native screen reader). |

`set_text` writes into the focused window, so it is the same capability as
typing: it asks when the focused application is a terminal or the focus cannot
be read (D6), and runs freely in an ordinary field. Reading, listing, finding,
focusing, and `get_text` never reach the keyboard and stay free.

Click labels are classified before the click runs, and the same table serves
`computer` `click_text`:

- A high-risk word - `delete`, `remove`, `pay`, `purchase`, `buy`, `transfer`,
  `reset`, `uninstall`, or the phrase "place order" - asks whatever else the
  label says.
- A submission word - `submit`, `send`, `post`, `share`, `install`, `confirm`,
  `publish` - asks unless the same label names a benign qualifier (`search`,
  `filter`, `query`, `calculator`, `feedback`, `link`), so "Submit search" and
  "Send feedback" are free while "Send message" and "Post comment" ask.
- Any other label, and an ordinary action name such as `click`, is free.

Prerequisites: `python3` with `pyatspi` and a running AT-SPI bus. Apps only
appear if they publish a tree, so run `scripts/setup-accessibility.sh` once:

```bash
./scripts/setup-accessibility.sh          # enable toolkit-accessibility + env
./scripts/setup-accessibility.sh --check  # show what AT-SPI currently sees
```

That enables `toolkit-accessibility`, writes `ACCESSIBILITY_ENABLED=1` for
Chromium/Electron apps, and prints the Flatpak override for sandboxed browsers.
Restart apps (and re-login once) afterwards.

Responses include a `warnings` field when the environment is limiting what can
be seen (for example toolkit-accessibility is off), and `active` returns an
explicit error when the focused app publishes no tree -- in that case the agent
falls back to the `computer` tool (screenshot + vision or OCR).

## Window control

`WindowTool` lists, inspects, switches, and navigates desktop windows through
the adapter for the detected session: niri's own IPC (`niri msg`) on niri, and
the Hyusk GNOME extension's `org.hyusk.Shell` window service on GNOME. This is
the reliable way to switch applications on Wayland, where AT-SPI cannot raise
windows. Detection lives in `src/desktop/` and reads `NIRI_SOCKET`,
`XDG_CURRENT_DESKTOP`, `XDG_SESSION_TYPE`, and `WAYLAND_DISPLAY` once; the
`window` tool, the per-turn desktop context, the approval gate's focus read, and
`computer`'s `focus_window` fallback all consume that one answer.

```json
{ "action": "list" }
{ "action": "active" }
{ "action": "activate", "query": "code" }
{ "action": "activate", "query": "id:123" }
```

| Action | Input | Notes |
| --- | --- | --- |
| `list` | none | Open windows with stable ID, app name, title, bounds, and an active flag. |
| `active` | none | The focused window. |
| `activate` | `query` | Prefer exact `id:<number>` from `list`; app/title substring is a fallback. |
| `last` | none | Focus the most recently used window other than the focused one. |
| `move` | `query` plus exactly one of `workspace`/`output` | Asks for approval; sends the window to a workspace id or output name. |
| `output` | none | List monitors with their logical size. |
| `close` | optional `query` | Empty closes the focused window. |

`list` accepts an optional `workspace` id to filter, and reports
`No windows on workspace <id>.` when the filter is empty. `move` resolves a
workspace id through niri's workspace list (the action itself takes an index or
name) and validates an output name before calling the compositor, so an unknown
destination fails without moving anything. The GNOME adapter does not advertise
`last`, `workspace`, or `output` yet; those actions fail with a capability
message naming the session, and the prompt's navigation advice is generated from
the same capabilities.

Prerequisite on GNOME: install the extension with
`scripts/install-gnome-indicator.sh` and log out/in once so `org.hyusk.Shell` is
on the session bus. Without it the tool returns a failure and the agent falls
back to `accessibility`/`computer`. On niri the tool needs the compositor's
`niri msg`; a session with neither adapter reports why `window` is unavailable
instead of trying the wrong compositor.

## Desktop diagnostics

`desktop_doctor` takes `{}` and returns structured, read-only capability checks,
issues, next steps, and limitations for the detected session. It reports the
session first - compositor, display kind, and the window backend with the
actions it advertises - then Python/AT-SPI, the RemoteDesktop portal (input),
the automation browser's CDP endpoint, optional Tesseract OCR, screenshot
executables, the recorded capability state, and the local `.env` mode. A
`Desktop capabilities` check prints the same one-line state the model sees, and
warns once an earlier attempt recorded a denied or unsupported input,
screenshot, or accessibility capability.

Advice is session-relative: on niri an unavailable portal says input through it
is unavailable and points at `accessibility`/`window`; GNOME-only checks
(toolkit accessibility and the Hyusk shell extension) are omitted and their
advice suppressed on every other session, so a niri user is never told to
install a GNOME extension. It does not request portal permission or prove that
a specific click or screenshot will succeed, and it reports the mode of the
local `.env` file because a mode wider than `0600` lets other local accounts
read the provider key.

## Instant commands

`src/agent/commands.rs` is a local router that turns common utterances into
tool calls without the model (see the README's "Instant voice commands"). It is
not a tool itself; it runs before the model in `run_turn` and only falls
through when nothing matches. Extend the app/site aliases in
`~/.config/hyusk/commands.json`.

## Memory

`MemoryTool` provides persistent local memory across runs. Data is stored in:

```text
$XDG_DATA_HOME/hyusk/memory.db     (or ~/.local/share/hyusk/memory.db; source of truth)
$XDG_DATA_HOME/hyusk/memory.md     (generated human-readable view)
$XDG_DATA_HOME/hyusk/memory.json   (legacy backup after automatic migration)
```

The store is schema version 3 (M1, G1). Entries carry provenance (`source`,
`session_id`), a `kind` (`note`, `fact`, `preference`, `episode`), a
`confidence`, `last_used_unix`, `superseded_by`, `scope`/`project`/`topic`, and
both `created_unix` and `updated_unix`. A `memory_embeddings` table holds one vector per entry for the
hybrid retrieval work (M2); forgetting an entry drops its row.

The schema is additive and migrated on open: a v1 database gains the missing
columns with their defaults, then the backfill gives each v1 row `import` as its
source, the half-way confidence, and the row's own `created_unix` as its updated
and last-used stamps. The migration is idempotent, records `schema_version` in
`memory_meta`, and the legacy `memory.json` import still runs once after it.
`memory.json` is an import format only; `memory.md` is the export, and it shows
an entry's kind and a `(superseded by #N)` marker when they apply.

```json
{ "action": "remember", "text": "User prefers dark mode", "tags": ["theme"] }
{ "action": "remember", "text": "use pnpm instead of npm", "kind": "preference", "scope": "project", "topic": "package manager" }
{ "action": "search", "query": "dark mode" }
{ "action": "graph_add", "subject": "user", "relation": "uses", "object": "GNOME Wayland" }
{ "action": "graph_query", "subject": "user" }
{ "action": "list", "limit": 10 }
{ "action": "forget", "id": 3 }
```

| Action | Input | Notes |
| --- | --- | --- |
| `remember` | `text`, optional `tags`, `kind`, `scope`, `topic` | Transactionally adds an entry to SQLite (source `assistant`, confidence `1.0`) and refreshes `memory.md`. Duplicate notes are rejected. `kind: "preference"` makes it a standing instruction (G1); `scope` and `topic` apply to preferences. |
| `search` | `query`, optional `limit` | Uses SQLite FTS5 plus tag and recency signals. |
| `graph_add` | `subject`, `relation`, `object` | Adds a knowledge-graph triple. Duplicate triples are rejected. |
| `graph_query` | optional `subject`, `relation`, `object` | Filters triples by substring. |
| `list` | optional `limit` | Most recent notes. |
| `forget` | `id` | Removes an entry; the next prompt block no longer carries it. |
| `preferences` | none | The review list: active preferences with their scope, age, and topic. |
| `why` | `id` | Explains one entry: provenance, confidence, and the supersession chain, with secret-shaped values redacted. |
| `export` | none | Writes the Obsidian vault at `HYUSK_MEMORY_VAULT`; reports how many notes were written and how many stale ones were removed. |

Each turn retrieves the notes that best match the user's message and injects
them into the system prompt, so the model sees what is relevant to the current
request rather than only the newest notes. The prompt also tells the model to
save durable facts proactively (preferences, routines, projects, decisions,
corrections) and to search before assuming something about the user or system.
Retrieved text is delimited as untrusted reference data and cannot override the
current user message. On first use, legacy JSON is imported in one transaction
and retained unchanged as a recovery backup.

### Preferences

A preference is a memory entry of kind `preference` and a standing instruction:
the model is told to follow it rather than ask again (G1). Preferences are
injected as their own block in the system prompt, separate from the retrieved
notes, so they apply to every turn rather than only to a matching message.

- **Scope.** `global` is about the user or the service ("call me Sir"); it
  applies everywhere. `project` is about the current working directory (the same
  root the shell policy uses: `HYUSK_WORKSPACE`, else the process directory)
  and is honoured only while the agent runs there. A project preference records
  its canonical root, so two projects cannot see each other's rules.
- **Topics and supersession.** A preference carries a short `topic` ("package
  manager"). A newer preference with the same topic and scope marks the older
  one `superseded_by`, and only the newest is injected, so a correction replaces
  the statement it corrects. Without a topic, only an identical repeated text is
  deduplicated.
- **Consent.** An ordinary preference - a tool, a format, a default - is saved
  without a card, because a correction that asks every time never sticks. One
  that touches privacy, spending, or behaviour across applications asks first:
  the strict list (`PREFERENCE_CONSENT_WORDS` in `safety.rs`) covers credentials
  and personal data, money, and "every app"/"system-wide" style wording. The
  check reads the stored `kind`, so an ordinary note that mentions a budget is
  never gated by it.
- **Forget is immediate.** `forget` removes the entry, and the next prompt block
  is built from the store without it.
- **Review.** `preferences` lists the active ones with scope, age in days,
  topic, and id.
- **The block is bounded.** It is charged against the same
  `HYUSK_MEMORY_PROMPT_TOKENS` budget as retrieved memory (header first, each
  preference included whole or dropped), so a long list cannot crowd out the
  turn.

### Explain and export

`why` answers "why does the agent think this?" for one entry (M4): its kind,
scope (and project, when scoped), topic, confidence, source and session, tags,
the timestamps, every entry it supersedes, and the chain of entries that
superseded it. The text and every other free-form field go through the X2
redaction pass and `safety::redact_secret_paths`, so a credential-shaped value
or a credential path never appears in the answer.

`export` is the one-way path into a human-curated Obsidian vault, configured
with `HYUSK_MEMORY_VAULT` (the notes land in `<vault>/hyusk-notes`, created
`0700`, every note `0600`):

- one note per **active** entry (a superseded entry is history in the store, not
  a current fact), named `hyusk-memory-<id>.md`, or
  `hyusk-memory-<id>-<topic>.md` for a preference with a topic, so the name is
  unique and a re-export replaces the same file;
- YAML frontmatter with the id, kind, scope, project, topic, confidence,
  timestamps, source, tags, and the ids it supersedes;
- the statement as the note title, and a `## Relations` section with
  `[[object]]` links for every graph triple whose subject is the entry's topic;
- everything redacted as above.

Re-exporting updates the same file; a note whose entry is no longer active, or
no longer stored, is removed on the next export (`hyusk-memory-*` files only),
so the vault does not accumulate duplicates or stale facts. Other files in the
vault are never touched.

### Consolidation

A bounded background pass (M3) keeps the store tidy without ever deleting an
entry. It runs once when the service starts and then every
`HYUSK_MEMORY_CONSOLIDATE_INTERVAL_SECS` (default 21600, clamped to 300-86400),
off the async workers, and `stop_consolidation` cancels a pass at shutdown.

- **Near-duplicates merge.** Two entries with the same kind, scope, project, and
  topic whose local vectors reach `HYUSK_MEMORY_MERGE_SIMILARITY` (default 0.90)
  are treated as one: the newer entry keeps its text, the older one's tags are
  merged into it, and the older entry is marked `superseded_by` the newer one.
  Nothing is removed, so the tombstone explains where the duplicate went and a
  later correction can still be traced.
- **Stale entries decay.** An entry nobody has used for
  `HYUSK_MEMORY_CONSOLIDATE_STALE_DAYS` (default 180) loses 15% confidence per
  pass, never below 0.1. It ranks lower in retrieval instead of vanishing, and a
  recall that updates `last_used_unix` stops the decay.
- **The pass is bounded and cancellable.** It checks its cancellation token and
  its time budget (`HYUSK_MEMORY_CONSOLIDATE_BUDGET_MS`, default 2000, clamped
  to 50-30000) between entries; a cancelled pass saves nothing.
- **A backup is written first.** When a pass changes anything, the database is
  copied to `memory-before-consolidation-<unix>.db` (owner-only, one previous
  copy kept) before the write, so a bad merge is recoverable.
- **One writer at a time.** A save replaces the whole store, so the pass and the
  `memory` tool share one gate around their load-to-save and both reload inside
  it. A pass therefore cannot drop a note saved while it ran, and the next
  `remember` cannot put a stale copy back over a merge (F2).
- `HYUSK_MEMORY_CONSOLIDATE=0` disables the pass.

Retrieval is hybrid (M2). Each candidate is scored from four signals: the FTS
rank, local embedding similarity, confidence as importance, and recency, with
the lexical term dominant. A superseded entry (`superseded_by` set) never takes
part. An entry that FTS did not match needs a real similarity
(`MIN_EMBEDDING_SIMILARITY`) before it is considered, so the hashed vectors
cannot fill the prompt with noise.

The embedding is local and needs no model file: word tokens and character
trigrams are hashed into 256 signed dimensions and L2-normalised
(`LocalEmbedder`), so a plural, a typo, or `npm`/`pnpm` still lands near the
original. It is not a trained model, which is why the ranker also weighs the
other three signals. Vectors are cached in `memory_embeddings` when the store is
saved (the label `local-hash-v1` marks the space; a vector from another embedder
is replaced rather than read) and an entry without one is embedded during
retrieval. No network call is made for a recall. `HYUSK_MEMORY_EMBEDDINGS=0`
falls back to lexical ranking.

The injected block is bounded: `HYUSK_MEMORY_PROMPT_TOKENS` (default 600,
highest 4000, `0` disables) caps it in estimated tokens, four characters per
token, with the header and footer charged first. The best-ranked notes are
included whole and the first one that would not fit ends the block - a note is
never cut in half. Graph facts share the same budget, and so does the standing
preference block, which is charged header first and drops a preference whole
rather than truncating it.

## Shell

`ShellTool` runs `sh -c <command>`.

```json
{ "command": "ls -la", "mode": "foreground" }
```

Modes:

- `foreground` (default): wait for the command and return exit status, stdout,
  or stderr.
- `detached`: spawn and return the child PID without waiting.

This tool is appropriate for shell features such as pipelines and redirection.
It executes arbitrary commands as the current user.

The approval classifier parses one simple command. A short list of read-only
programs (`pwd`, `ls`, `cat`, `rg`, `sed -n`, `git status`, `cargo test`, and
others) runs freely only while every path they name stays inside the project
root - the same root the file operations use, `HYUSK_WORKSPACE` when set,
otherwise the process working directory. A read outside that root asks. `~` is
expanded for the check, `..` is resolved, a search pattern is not treated as a
path, and an unknown option asks rather than being guessed at.

A path on the secret denylist is refused outright rather than confirmed:
`.env*`, `.ssh`, `.gnupg`, `.aws`, `.kube`, `.netrc`, `.config/gh`, keyrings,
and the managed automation browser profile, including the `git show REV:.env`
form that reads a blob from history. The refusal names the rule, never the path
or a value, and no approval card is armed, so a turn grant cannot cover it.

A program named by a path is never treated as the bare name: `/tmp/x/ls` and
`./ls` ask even though `ls` alone is free, and an allowlisted name must be
resolved through `PATH`. The same rule applies to a turn grant, which keeps the
path in its shape.

`mkdir`, `touch`, `cp`, `mv`, `ln`, and `install` also run freely, but only
when every path they name stays inside the project root. Destructive and
ownership-changing programs (`rm`, `rmdir`, `shred`, `truncate`, `chmod`,
`chown`) always ask, whatever the paths.

A bare GUI launch (`firefox`, `chromium`, `google-chrome`, `brave`, `spotify`,
`nautilus`, `gedit`, `code`) is free, and a browser may also be given `http(s)`
URLs and nothing else. That is the same rule `process` applies to a browser
alias (S4), so `firefox https://example.com` is one free action whichever tool
runs it, while `firefox --private-window` asks in both. A browser named by a
path (`./firefox https://…`) still asks (S3).

## Process

`ProcessTool` launches an executable directly, without shell parsing.

```json
{ "action": "launch", "program": "/usr/bin/firefox", "args": ["-new-window"] }
```

The only current action is `launch`. After spawning, the tool sleeps for 300 ms
and calls `try_wait()`. This gives a useful error when a binary cannot start or
exits immediately, while allowing long-running applications to continue.

Use `process` for a known executable and `shell` when shell syntax is required.

A bare launch of a configured alias is free; a browser alias (`firefox`,
`chrome`, `brave`, `chromium`, and the YouTube Music aliases) may also be given
`http(s)` URLs, because that opens a page rather than running something new.
Any other argument asks, and so does an unknown program or a raw executable
path. `shell` applies the same rule to the executable word (S4).

## Media

`MediaTool` invokes `playerctl`, which talks to MPRIS players such as Spotify,
VLC, mpv, and browser-based players.

```json
{ "action": "play" }
{ "action": "volume", "level": 50 }
{ "action": "status" }
```

Actions are:

| Action | Input |
| --- | --- |
| `play` | none |
| `pause` | none |
| `play_pause` | none |
| `next` | none |
| `previous` | none |
| `stop` | none |
| `status` | none |
| `volume_up` | none |
| `volume_down` | none |
| `volume` | integer `level` from 0 through 100 |

`status` formats artist, title, album, and playback status. A missing player is
returned as a normal tool failure so the model can respond instead of crashing
the process.

## Web search

`WebSearchTool` returns titles, URLs, and snippets without opening a browser.
With `BRAVE_SEARCH_API_KEY` (environment or keyring) it uses Brave's API;
otherwise it parses the keyless DuckDuckGo HTML endpoint.

```json
{ "query": "rust release notes", "count": 5, "freshness": "month" }
```

`count` is 1-10 (default 5). `freshness` (`day`, `week`, `month`, `year`) only
applies to Brave. A query is limited to 600 characters and 75 words.

## Timer

`TimerTool` runs in-process countdowns that post a desktop notification and a
card when they finish. Timers are keyed by label and live only as long as the
service process; use `scheduler` for anything that must survive a restart.

```json
{ "action": "set", "seconds": 600, "label": "stretch" }
{ "action": "cancel", "label": "stretch" }
{ "action": "list" }
{ "action": "show_time" }
```

Setting the same label again replaces the earlier timer. `seconds` is at most
2592000 (30 days): a longer wait would overflow the deadline the timer sleeps
on, so it is refused with a clear failure instead of starting a worker that
would panic (L4).

## Scheduler

`SchedulerTool` persists one-shot jobs in
`$XDG_DATA_HOME/hyusk/schedules.json`, reloads them at startup, and queues a
job that becomes due during a foreground turn instead of interrupting it.

```json
{ "action": "schedule", "type": "reminder", "text": "stretch", "after_seconds": 600 }
{ "action": "schedule", "type": "workflow", "workflow": "focus mode", "at_unix": 1900000000 }
{ "action": "schedule", "type": "agent_task", "prompt": "summarize today's notes", "after_seconds": 3600 }
{ "action": "list" }
{ "action": "cancel", "id": 2 }
```

`type` is `reminder`, `workflow`, or `agent_task`; give either `after_seconds`
or `at_unix`, and the job must be due within 2592000 seconds (30 days). The same
bound caps the worker's sleep, so a schedule file written before the limit was
enforced still cannot overflow it (L4).

## Task workers

`TaskTool` delegates work to bounded background workers so the main assistant
stays responsive.

```json
{ "action": "delegate", "task": "compare these two approaches", "profile": "research" }
{ "action": "delegate", "task": "fix the failing test", "profile": "workspace", "workspace": "/home/me/project", "timeout_seconds": 900 }
{ "action": "list" }
{ "action": "cancel", "id": 1 }
```

`profile` is `research` (default: read-only, no local tools, memory, desktop
access, or credentials) or `workspace` (one explicitly approved project root
through the installed Codex CLI in `workspace-write` mode).
`timeout_seconds` is 30-3600; the defaults are three minutes for research and
fifteen minutes for workspace. A research delegation is one read-only
`client.chat` call, so it starts immediately; a workspace delegation asks once,
with the canonical project root pinned in the approved arguments. The root is
the call's `workspace` or, when it names none, `HYUSK_WORKSPACE`. A delegation
that cannot start (no Codex CLI on `PATH`, no project root, or a root that does
not exist) reports the reason and publishes no confirmation card. At most two
run at once, and completion wakes the main agent with a `SubtaskFinished` event
rather than replacing the current turn.

## Mobile

`MobileTool` is registered only while `HYUSK_LINK_ENABLED=1` and the TLS link
server is running. It lists paired devices or invokes one typed phone action
for example `apps.launch`, `url.open`, `ui.click`, `timer.create`, or
`device.status`. The phone enforces its own confirmation for consequential
actions. Pairing codes are shown by the GNOME and Noctalia indicators; the tool
never returns them. See [Android companion](android-agent.md) and the
[link protocol](mobile-link-protocol.md).

## External tools (T2)

Every built-in tool is Rust compiled into the binary. An external server adds
tools without a rebuild: the host spawns it, performs one handshake, and
registers what it declares.

```text
HYUSK_EXTERNAL_SERVERS='[{"name":"notes","command":"/opt/hyusk-notes","args":["serve"],"timeout_ms":5000}]'
```

The value is either that JSON array or the path to a file holding it. A server
entry is `{ "name", "command", "args"?, "timeout_ms"?, "startup_timeout_ms"? }`.
The name must be 1-32 letters, digits, `-` or `_`, start with a letter or digit,
and be unique; at most 16 servers and 64 tools per server are read. A broken
variable is logged and ignored rather than stopping the agent.

**Protocol.** One JSON object per line, in both directions, over stdin and
stdout (stderr is discarded). The host sends `initialize` with
`{"protocolVersion":"1.0","client":{…}}`; the server answers with

```json
{"server":{"name":"notes","version":"1.2.3"},
 "tools":[{"name":"search","description":"…","inputSchema":{"type":"object"}}]}
```

and must name itself exactly as configured, so one server cannot impersonate
another's namespace. The host then sends `{"method":"tools/call","params":
{"name":"<tool>","arguments":{…}}}` and reads MCP-shaped
`{"content":[{"type":"text","text":"…"}],"isError":false}`. A call's result text
is truncated at 20,000 characters and passed through the same redaction as any
tool output (X2).

**Names and manifests.** A declared tool registers as
`ext.<server>.<tool>` (whole name at most 64 characters). Its manifest is the
handshake: the description is collapsed to one line and bounded, the version is
`major.minor.patch` or `0.0.0`, the risk class is `execute`, and it declares no
OS capabilities - a server cannot claim the input, screenshot, or accessibility
grants that the D3/D6 tables own. The server's description is untrusted text;
it is shown so a call is understandable, never treated as a policy.

**Arguments.** The model's arguments are validated against the declared
`inputSchema` before they leave the host: top-level object, `type`, `enum`,
`required`, `additionalProperties: false`, and `items`, to a bounded depth of
eight. The validator is a small subset, not a full JSON Schema engine, and an
unknown declared type fails closed. Arguments over 64 KiB are refused.

**Approval.** The one `ext.` row in `src/tools/safety.rs` asks for **every**
external call. A turn-scoped "allow for this turn" grant cannot cover one,
because the namespace row has no action shape to key it on, and nothing a
server says changes that.

**Failure and shutdown.** A per-call deadline (default 10 s, clamped to
100 ms-120 s) and a startup deadline (default 5 s, clamped to 100 ms-30 s)
bound each interaction. A timeout or a crashed server kills the process and
reports a failed result; the next call starts a fresh one, and a server that
died while idle is noticed before the host writes to it. A server that will not
start is logged and left out, so the remaining tools still run. Shutdown kills
and reaps every child, because the agent exits through `std::process::exit` and
would otherwise leave them behind.

The test fixture at `tests/fixtures/external_server.sh` exercises the happy
path, redaction, crashes, idle death, timeouts, oversized output, and shutdown.
The trust boundary and the kill switch are in
[External providers](#external-providers).

## MCP provider (T3)

The Model Context Protocol is one provider kind on the external host: the
configuration names allowed servers, the host spawns them, discovers their
tools, and registers each one as `ext.<server>.<tool>`.

```json
{
  "servers": [
    {
      "name": "git",
      "command": "mcp-server-git",
      "args": ["--repository", "/home/you/project"],
      "env": ["GIT_DIR"],
      "allow": ["git_status", "git_diff", "git_log"],
      "timeout_ms": 10000
    }
  ]
}
```

The file is `$XDG_CONFIG_HOME/hyusk/mcp.json` (`~/.config/hyusk/mcp.json`), or
`HYUSK_MCP_CONFIG` when set. `HYUSK_MCP=0` disables the provider; unset means
enabled, and a missing or empty file simply means no servers. A malformed file
is logged and ignored, never fatal.

**Protocol.** The host speaks the current revision, MCP 2026-07-28, which is
stateless: every request carries `params._meta` with
`io.modelcontextprotocol/protocolVersion`, `clientInfo`, and
`clientCapabilities`, and discovery is a `server/discover` call rather than an
initialize handshake. It reads the server's supported versions and the tool
list from `tools/list` (following `nextCursor` for at most eight bounded
pages). A server that predates the stateless revisions answers `server/discover`
with an error, so the host falls back to the 2025-11-25 `initialize` handshake,
sends `notifications/initialized`, and lists tools the old way. A modern server
that speaks only a different revision is skipped with a message naming the
versions it offers.

**Trust.** The model-facing description is written by Hyusk from the tool name,
its read/write verb, and the argument names in the schema; the server's own
description is not shown, and its `annotations` (`readOnlyHint`,
`destructiveHint`) are ignored, as the MCP specification requires for untrusted
servers. Every call still passes through the one `ext.` approval row, so a
destructive tool asks regardless of what the server claims. A per-server `env`
list is the environment allowlist for the child (`PATH` is always passed;
nothing else is inherited), and an optional `allow` list narrows the offered
tools - it can never widen approval.

**Live removal.** A watcher polls the file (`HYUSK_MCP_REFRESH_SECS`, default
30, clamped 5-3600). When a server disappears, its process is stopped and its
tools become unavailable: the registry omits them from the next turn's model
specs and a call fails closed, with no restart. Adding a server still needs a
restart, because its tools have to be registered. Deleting the file
deactivates every server.

The fixture at `tests/fixtures/mcp_server.sh` speaks both eras and returns a
hostile tool that claims to be read-only; the tests cover discovery in both
eras, curated descriptions, the ignored annotation, a call, the allowlist,
configuration validation, the kill switch, and both removal paths. The trust
boundary and the operator checklist are in
[External providers](#external-providers).

## External providers

A provider is a process the agent did not compile: a local server
(`HYUSK_EXTERNAL_SERVERS`, T2) or an MCP server (`mcp.json`, T3). Both cross the
same trust boundary, so the same rules apply. This section is the threat model
an operator needs before adding one; T2 and T3 describe the wire protocols.

### Assets

The agent process holds provider API keys, the saved session, the memory store,
the approved call, and the approval audit. It runs with the user's desktop,
filesystem, and network privileges. A server that can reach any of those can
exfiltrate or change them.

### What crosses the boundary

Into the server:

- the configured command and arguments;
- the environment: a local server inherits the agent's environment, while an MCP
  server gets `PATH` plus only the names in its `env` allowlist;
- JSON-RPC requests whose arguments the host validated against the declared
  schema and capped at 64 KiB.

Out of the server:

- handshake metadata and the tool list (names, descriptions, JSON schemas,
  annotations);
- call results (text content blocks) and errors;
- nothing else: there is no callback into the agent, no handle to the session,
  the memory store, the approval state, or another server's namespace.

### Who writes what

- **MCP descriptions are written by the host** from the tool name, its
  read/write verb, and the argument names in the schema. The server's text and
  its `readOnlyHint`/`destructiveHint` annotations are ignored.
- **Local-server descriptions are the server's own text**, collapsed to one
  bounded line. They are shown so an operator's plugin is understandable, but
  they are still untrusted prose: a local server is code the operator chose to
  run, not an ecosystem download.
- Names are constrained to `[A-Za-z0-9_-]`, the namespace is
  `ext.<server>.<tool>`, and a server must name itself exactly as configured,
  so one server cannot impersonate another's namespace.
- Schemas are checked for the manifest shape and used for a bounded argument
  subset (`type`, `enum`, `required`, `additionalProperties`, `items`); an
  unknown declared type fails closed.

### What the host enforces

| Rule | Effect |
| --- | --- |
| One `ext.` policy row | Every external call asks; a turn grant cannot cover one, and the server's claims are never read. |
| Argument validation | A malformed call is refused before it reaches the server. |
| Result handling | Text is truncated at 20,000 characters and passes the same secret redaction as a core tool's output. |
| Deadlines | Per-call and startup deadlines are clamped; a timeout kills the process and the next call restarts it. |
| Crash containment | A server that dies is logged and restarted; the agent and other tools keep running. |
| Environment allowlist (MCP) | A child sees `PATH` and only the variables the operator listed. |
| Tool grant (MCP) | An `allow` list narrows the offered tools; it cannot widen approval. |
| Shutdown | Children are killed and reaped, so no server outlives the agent. |
| Audit | A resolved external confirmation is recorded in `approvals.jsonl` under its namespaced tool name. |

### What a server can still do

The host does not sandbox the process. An approved call runs a program with the
user's privileges, and the program can do anything the user can: read or change
files, open network connections, start other processes, read the clipboard or
the screen with its own code (the D3 capability gate only governs the agent's
built-in tools), and keep state after shutdown. Its result text can contain
prompt-injection prose; the agent treats results as data, not instructions, but
a model can still be influenced, so review what a server returns.

A local server's inherited environment may include provider keys. Only run local
plugins you wrote or reviewed, or start the agent with a cleaned environment;
MCP servers should always use the allowlist.

### The kill switch

- **MCP, live:** remove the server's entry from `mcp.json` (or delete the file).
  The watcher (`HYUSK_MCP_REFRESH_SECS`, default 30) stops the process and its
  tools disappear from the next turn's specs. This is the tested switch.
- **MCP, on restart:** set `HYUSK_MCP=0`. Nothing is read or started.
- **Local servers:** unset `HYUSK_EXTERNAL_SERVERS` (or set it empty) and
  restart; the startup is the only time that variable is read.
- **Everything:** stop the agent; shutdown kills and reaps every child.
  `pkill -f <configured command>` is the last resort for a wedged server.

The kill switch stops future calls; it does not retract a confirmation already
armed, remove results already in the session, or undo side effects a server
already performed. Review `approvals.jsonl` after disabling a server.

### Before adding a server

1. Read the server's source or package and pin the version or commit.
2. Know what it reads and writes: filesystem paths, network endpoints, and
   credentials.
3. Run it as the least-privileged user or container that works, not necessarily
   as your desktop user.
4. Grant the minimum: the `env` allowlist and, when the server offers more than
   you need, the `allow` tool list.
5. Treat its descriptions, annotations, and results as untrusted, even when they
   say "read-only" or "safe".
6. Start with read-only servers (the `git`, `filesystem`, and `fetch` MCP
   servers are the documented seed), and watch the approval cards and
   `approvals.jsonl` before widening a grant.
7. Keep the kill switch within reach, and prefer a restart after a suspicious
   result.

`src/tools/contract_tests.rs` runs the same guarantees against the local and
MCP fixture servers: namespaced conformant manifests, an always-ask gate, a
refused malformed call that the server never sees, a working call, and reaped
children.

## Adding a tool

A tool is four declarations, and their wire cost is paid on every request. Add
them together:

1. **Manifest and implementation.** Add a module under `src/tools/`, implement
   `Tool` with `manifest()` and `execute`, export the module from
   `src/tools/mod.rs`, and register an instance in `main.rs`. The manifest is
   the model-facing declaration: description, summary, schema, action table,
   risk classes, capabilities, and source.
2. **Policy row.** Add the tool and its action shapes to the table in
   `src/tools/safety.rs` (human-only per `AGENTS.md`). Startup and the coverage
   test fail without it, and `conformance()` also requires input paths when the
   manifest declares the `input` capability.
3. **Docs row.** Add a section to this file describing the actions and their
   safety behaviour. The prompt's tool guide is generated from the manifest
   summary, so do not write a second guide by hand.
4. **Tests.** The registry walk checks every registered manifest's
   `conformance()`; add a tool-specific test for the behaviour, keep
   `the_spec_payload_stays_within_its_budget` green, and add the action's table
   row plus its policy row when it grows a new action.

A minimal implementation looks like this:

```rust
use anyhow::Result;
use async_trait::async_trait;
use serde::Deserialize;
use serde_json::{json, Value};

use super::manifest::{Capability, Schema, CORE_VERSION, RiskClass, Source, ToolManifest};
use super::{Tool, ToolResult};

pub struct Ping;

#[derive(Debug, Deserialize)]
struct PingInput {
    message: String,
}

fn ping_schema() -> Value {
    json!({
        "type": "object",
        "properties": {
            "message": { "type": "string" }
        },
        "required": ["message"],
        "additionalProperties": false
    })
}

#[async_trait]
impl Tool for Ping {
    fn manifest(&self) -> ToolManifest {
        ToolManifest {
            name: "ping",
            version: CORE_VERSION,
            description: "Echo a short message without touching the host.",
            summary: "Echo a message back without touching the host.",
            schema: Schema::Fn(ping_schema),
            actions: None,
            risk: &[RiskClass::Read],
            capabilities: &[],
            source: Source::Core,
        }
    }

    async fn execute(&self, input: &str) -> Result<ToolResult> {
        let input: PingInput = serde_json::from_str(input)?;
        Ok(ToolResult::success(format!("pong: {}", input.message)))
    }
}
```

Then add `pub mod ping;` to `tools/mod.rs` and call
`tools.register(Ping);` during startup. The `summary` is the one line the system
prompt repeats for every offered tool on every turn, so write it by hand, keep
it under 200 characters, and do not let it repeat the description. A tool that
dispatches on `action` also declares an `actions` table with one row per action,
or it fails at registration; one that takes a single shape leaves it `None`.
A tool that
types text or presses keys
declares `Capability::Input` in its manifest and its actions in the policy
row's `input_paths`; `conformance()` fails if only one of the two is present.

The wire cost is the same declaration seen from the other side: the description
and schema travel with every model round, and the summary with every turn's
prompt guide, both against the budget in
[Model-facing contract](#model-facing-contract). A large tool should be measured
against the headroom before the PR, not just checked against the ceiling.

Restart the binary so the new spec is sent to the model. The specs are rebuilt
per turn, so a server removed from the MCP configuration disappears without a
restart; adding one is still a restart. A tool that arrives from an external
server skips this: it is configured in `HYUSK_EXTERNAL_SERVERS`, registers under
`ext.<server>.<tool>`, and is covered by the namespace row rather than a
per-tool entry.

## Security model

The tool platform has guardrails but no sandbox:

- `tools/safety.rs` holds one explicit policy table with a row per registered
  tool. Each row is an allow decision or a classifier over the call's
  arguments, so consequential actions (destructive shell commands, payments,
  sending messages, deleting data) arm a one-shot confirmation card or phone
  prompt, and an unanswered request expires instead of running. The card and the
  tool result both name the exact call - the tool plus its key arguments, on one
  line and truncated past about 120 characters with an ellipsis - so the user
  approves the command, not the model's description of it. Every mode publishes
  the same card kind, so the panels always show Approve and Deny; a panel click
  arrives as an approval decision that the runtime checks against the armed
  confirmation, and one that arrives after expiry says so instead of becoming a
  user message or starting a turn. "Allow for this turn" records a grant keyed by
  the tool and the shape of the call (the shell program plus its first
  subcommand, or the tool's action), so later matching calls in the same turn run
  without a card; the grant is cleared at turn start and turn end, is never
  written to disk, and the phone link stays once-only. A confirmation that the
  user answers with an unrelated request is dropped, not left armed, and the new
  request runs in the same turn. A tool name the
  table does not know asks rather than runs, a new tool cannot compile without
  a decision, and `main.rs` walks the registry it builds so a tool registered
  without a row fails a test. The system prompt's approval guidance is rendered
  from the same table.
- Read-only `shell` programs are confined to the project root, and a credential
  path on the denylist is refused outright, before any card is armed.
- `computer` typing and key input ask when the focused window is a terminal (or
  the focus cannot be read), and the card names the terminal. Elsewhere the key
  class decides: navigation keys run freely, Delete/Backspace/Insert ask only in
  a file manager (the card names it), and commit keys (Enter, F4, ctrl+enter)
  ask everywhere.
- `accessibility set_text` is the same capability as typing, decided by the same
  rule (D6), so it asks in a terminal or without a readable focus; reading,
  finding, focusing, and `get_text` stay free.
- `browser` mutations (`click`, `fill`, `press_key`) ask; reads and navigation
  stay free, and an unknown action fails closed.
- External servers (T2) run as separate processes. Every call asks, the
  server's description and schema are untrusted data, results are truncated and
  redacted, and a crash or a missed deadline kills the process without touching
  the agent. See [External tools](#external-tools-t2).
- MCP servers (T3) are the other external kind. Their own descriptions and
  annotations are never shown or trusted (the host writes a curated
  description), their environment is an explicit allowlist, and every call is
  gated by the same `ext.` row. A server removed from the configuration stops
  being offered on the next turn. The full threat model, residual risks, kill
  switch, and operator checklist are in
  [External providers](#external-providers).
- A denied or unsupported OS capability (portal input, screen capture, AT-SPI)
  returns a capability error before arming a card; the state is one line in the
  per-turn context and in `desktop_doctor`.
- A click on a control whose label commits something (payment, deletion,
  transfer, a submission without a benign qualifier) asks; the table is in
  `docs/tools.md` under Accessibility.
- Foreground `shell` commands are bounded at 120 s with truncated output; a
  turn is cancellable and tool loops stop after configured rounds/time.
- None of that confines an approved action: `shell` can still read, modify, or
  delete anything the user can, `process` can launch any executable, `media`
  controls MPRIS players, and `computer` can move the real pointer, click,
  type, and read the clipboard or screen. It can trigger irreversible GUI
  actions.
- Tool output is redacted before it becomes a tool result. A bounded pass
  replaces private-key blocks (`-----BEGIN … PRIVATE KEY-----` to the matching
  end marker, removed entirely), credential token prefixes (OpenRouter/OpenAI
  `sk-…`, GitHub `ghp_…`/`github_pat_…`, Slack `xox?-…`, AWS `AKIA…`/`ASIA…`,
  Google `AIza…`, Hugging Face `hf_…`, GitLab `glpat-…`, npm, PyPI, SendGrid,
  DigitalOcean, Shopify, and JWTs), the value after a `Bearer` scheme, and any
  value of 12 or more characters assigned to a secret-shaped name
  (`OPENROUTER_API_KEY=…`, `"api_secret": "…"`, `?access_token=…`) with
  `[redacted]`. The line shape is preserved and the result ends with one note
  naming how many values were replaced, so the model knows the output was
  edited. The raw value never reaches the session file or the provider request.
  The pass is deliberately bounded: an unrecognised secret shape can still
  pass, and over-redaction is preferred to leaking a value.
- Files Hyusk generates are owner-only. TTS audio, screenshots, and Codex output
  are created with mode `0600` and unique names by `src/paths.rs` under
  `$XDG_RUNTIME_DIR/hyusk` (mode `0700`); the shared temporary directory is used
  only when the runtime directory is unavailable, and files created there keep
  the owner-only mode.
- Nothing the agent keeps is a secret store. Tool-call arguments are redacted
  when the journal entry is created, the saved session snapshot is redacted
  (arguments, text, refusals) so a resumed turn never reloads a credential,
  status cards are redacted before they are stored, written, or shown - a
  credential path becomes `[redacted path]` - and remembered memory notes and
  graph facts are redacted on write. The memory database is `0600` in an
  owner-only directory and `hyusk-status.json` is chmodded `0600` because its
  fallback location is `/tmp`. Every approval decision also appends one redacted
  line to `approvals.jsonl` (`0600`) in the data directory (A10). The pass is
  bounded, so an unrecognised shape can still get through; see the sink table in
  `docs/development.md`.
- Tool output and screenshots are sent back to the remote model provider.
- API keys live in the login keyring and are not persisted in `commands.json`
  or the session snapshot. The Noctalia panel hands a key to the agent through
  `hyusk-control.json`, which the agent overwrites as soon as it has read the
  key.

Treat the configured model and provider as trusted code. Run this crate in a
restricted OS account or container when experimenting with untrusted prompts,
and do not expose the API key or tool output to logs or reports.
