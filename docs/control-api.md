# The control API

agwinterm is scriptable through a local named pipe speaking newline-delimited JSON, with
`agwintermctl` as the CLI wrapper. `agwintermctl --help` lists the core verbs and the agent skill
(`agwintermctl install skill`) carries the full set; this page collects the
replies a script can rely on, and the ones that answer a question a script would otherwise have to
guess at.

Related pages: [launching a session command](session-commands.md), [session HUD](session-hud.md),
[workspace navigation](navigation.md), [quick terminal](quick-terminal.md),
[native picker](native-picker.md), [`image frameshm`](specs/image-frameshm.md). The subset agliteterm
shares is canonical in [`tests/conformance/control-api.json`](../tests/conformance/control-api.json).

## Reaching an instance

Inside a session you get `AGWINTERM_SESSION_ID`, `AGWINTERM_WINDOW_ID` and `AGWINTERM_PIPE`, so a
bare `agwintermctl` targets the instance and pane it runs in. `--pipe <name>` addresses another one
(a Debug build is `agwinterm-dev`). Target defaults to `$AGWINTERM_SESSION_ID` when not given. Run
`agwintermctl install skill` (or the palette entry) to teach Claude Code / Codex the full verb set.

The CLI waits at most 30 s for the app's reply and then exits 1 with "no reply from agwinterm within
30 s" (the request may still have been carried out). `--timeout <seconds>` changes the limit and
`--timeout 0` removes it. `session overlay open --block` answers when its overlay closes, so it waits
without a limit unless `--timeout` is given. A hook or script that runs `agwintermctl` under its own
deadline should pass a shorter `--timeout`, so the CLI gives up before the runner abandons it.

## A tour

```powershell
agwintermctl tree --json                     # workspace/session tree (+ splits, badges, overlays, paneOverlays)
agwintermctl window state                    # sidebar/fullscreen/active read-back
agwintermctl sidebar width 300               # move the divider; the reply is the width in effect
agwintermctl session split on --axis horizontal   # stack the panes; the reply is the split pane's id
agwintermctl session split close --target <pane>  # close EITHER pane; the reply is the survivor's id
agwintermctl session swap                    # the two panes change places; every id stays where it was
agwintermctl session status blocked --sound  # report agent status (a dot + bell in the UI)
agwintermctl notify "build finished" --category ok  # green unread badge when the session is not in view
agwintermctl session new --name build        # from a pane: lands in THAT pane's workspace, not the last-clicked one
agwintermctl session new --name build --workspace-name CI --create-workspace
agwintermctl session new --workspace no-such   # refused, no session: an unknown workspace is never swapped for the active one
agwintermctl session type "npm test`n"       # type into the active session
@"
say "hi"
"@ | agwintermctl session type --stdin   # text with quotes/newlines: stdin as bytes (see below)
agwintermctl session overlay open "git diff" --size-percent 60
agwintermctl session hud "Reviewing" --spinner --position top-right  # passive status, shell stays usable
agwintermctl session hud update "Ready"                             # replace message in place
agwintermctl session hud close
agwintermctl session overlay open "lazygit" --pane right    # over the right pane only; the left pane stays live
agwintermctl session overlay text --pane right --all        # the overlay's own screen + scrollback (session text reads the shell under it)
agwintermctl session restore "npm run dev" --target <pane>   # re-run on every restart; reply names the pane
agwintermctl restore capture                 # capture every pane's running command into its restore slot NOW, not only at quit
agwintermctl session rename api              # the custom name in the sidebar and title bar
agwintermctl session context "reviewing PR 226, left pane is the diff"   # one line of what the session is FOR; survives a restart
agwintermctl session tint purple             # colour the session NAME in the sidebar; `clear` removes it
agwintermctl dashboard build test deploy     # grid overview of chosen sessions
agwintermctl theme set "Tokyo Night"         # retint the whole window
agwintermctl window new --name scratchpad    # open a second window
agwintermctl surface cursor --target <pane>  # the caret column of a pane, as a bare integer
agwintermctl version                         # which CLI ran, and which app answered the pipe
```

## Notification categories

`agwintermctl notify "message" [--title "Title"] [--category ok|normal|attention]` sends a
notification to a session. Raw control requests use `{"cmd":"notify","args":{"body":"message",
"category":"ok"}}`. The category is optional: omitted notifications and OSC 9/777 notifications
remain `attention` (red) for compatibility. Unknown values are refused without delivery. An older
server ignores the optional field and still displays a red badge, so scripts that depend on the
new colors should check the serving app version first.

The unread count remains the total number of messages. Its color reflects the highest-priority
unread category: `attention` red, then `normal` yellow, then `ok` green. Visiting the session or
running `session seen` clears the count and category. A notification in the currently focused pane
does not add an unread badge while the window is active. The agent-status circle is independent.
The three badge colors can be changed in Settings → Notifications or with `agwintermctl config set
notification-color-ok "#RRGGBB"` (likewise for `notification-color-normal` and
`notification-color-attention`). This changes only presentation, not category priority or the count.

## `surface cursor`

Returns the caret **column** and nothing else, so "is that agent's composer empty before I type into
it" is a comparison, not a hunt for its placeholder text. A different column is proof of a draft; the
same column is not proof of none (a draft exactly one wrap width long parks the caret where it
started), so back a match with `session text` of that row. It resolves its target exactly as
`session text` and `session type` do, so the pane you check is the pane you type into.

## `session text --styles`

`agwintermctl session text --styles [--all|--lines N] [--target ID]` reads text and its
rendering attributes. The wire request is `session.text` with `args.styles: true`.
The CLI prints the result object below; adding `--json` keeps the usual `{ok,result}` envelope.
Omitting `styles` or setting it to false keeps the existing plain string result unchanged.

```json
{"cols":80,"rows":[{"row":0,"runs":[{"col":0,"width":2,"text":"> ","faint":false,"bold":false,"italic":false,"underline":false,"inverse":false,"strike":false,"fg":"default","bg":"default"},{"col":2,"width":10,"text":"suggestion","faint":true,"bold":false,"italic":false,"underline":false,"inverse":false,"strike":false,"fg":"default","bg":"default"}]}],"cursor":{"row":0,"col":2}}
```

Rows and columns are zero-based grid coordinates. Row 0 is the top of the visible screen;
negative rows are scrollback (`-1` is the newest history row). Each run's `col` and `width`
describe its grid extent, including the second cell of a wide glyph; spacer cells add no text.
UTF-16 length or Unicode character count is **not** its width. All six flags are always present;
`faint` is SGR 2 (dim), and `inverse` is reported as stored, without swapping foreground/background.
Colours are the program's specifications, independent of the current theme: `default`, `idx:N`
(palette index 0–255), or lowercase `#rrggbb` for truecolor. Adjacent cells with identical
attributes and colour specifications merge into one run.

The cursor and runs come from one locked snapshot of the pane's emulator (the local replica for
a server session). The cursor column can equal `cols` while wrapping is deferred. This is a
text-oriented attribute view: all trailing Unicode whitespace, including styled spaces and
U+3000, is trimmed just like plain `session text`. Trailing empty rows are omitted; interior
empty rows have `runs: []`. Joining run texts per row, then rows with newlines, reproduces the
plain dump. A cursor on a trimmed-empty row is still returned, even when that row is omitted.

Default selection is the visible screen. `--lines N` selects the last N rows ending at the
screen bottom, reaching into history when needed (`0` means the screen); `--all` includes all
history. `--all` with `--lines` is refused. Restored history seeded from plain text is marked
dim by the emulator, so these restored rows also report `faint: true`.

For a known single-line composer that renders suggestions with SGR 2, find the cursor's row
and select runs where `run.col + run.width > cursor.col`. If all those runs are faint (or the
row has no text), the suffix is consistent with an empty composer showing a suggestion.
A non-faint overlapping run distinguishes a real draft, including one whose caret moved back
inside that run. This is an application-specific heuristic: verify the composer and any text
before the caret, and handle its cursor decoration if it uses inverse video. Grey text encoded
with a palette/RGB colour instead of SGR 2 needs that application's colour convention; colour
alone is not proof of an empty composer. The snapshot does not reserve the pane against later input.

Targeting is unchanged, including quick-terminal and overlay **ids**. `session overlay text
--styles` is refused before reading; use `session text --styles --target <overlay-id>`. agliteterm implements
the same reply over its own row selection (see [parity tracker](lite-parity.md)).

## `statusChangedAt` in `tree --json`

Each session reports `statusChangedAt` — epoch **seconds** of the last status write on the pane whose
status the node shows, restamped even when the same status is re-asserted. `now - statusChangedAt` is
how long ago that agent last spoke, which is what separates a working agent from one whose hook died.

In a split session it is the clock of the pane whose status won: a write to a pane that loses the
aggregate does not move it, but panes tied at the winning status all do. Two `active` panes report
the freshest of the two, so the session-level age cannot tell a dead hook from a live one beside it
(nothing reports the stamp per pane).

## `paneCwds` in `tree --json`

A tool outside agwinterm has no other way to tell which pane holds which project. agwinterm puts
`AGWINTERM_SESSION_ID` into the environment of the process it starts, so a pane running
`wsl.exe -d Ubuntu -- launcher.sh` or `ssh <host> <command>` launches the real program in an
environment that never received it, and nothing running there can name its own pane. agwinterm reads
the directory off the pane rather than off the process, so it stays right behind such a wrapper.

Each session node carries `paneCwds`, an object keyed by pane id giving that pane's working
directory: the live OSC 7 cwd when the shell reports one and that directory still exists, else the
directory the pane was launched in. The existence test is what keeps the value openable — a pane whose
cwd has since been deleted, or whose `\\wsl$\…` path is unreachable because the distro is down,
reports its launch directory rather than a path the caller cannot enter.
A pane whose directory is unknown is absent, and a session where no pane's is known omits the key
— the same spelling `restoreCommands` and `capturedCommands` use for "none".

Keying it by pane id rather than listing it in pane order like `foregroundShells` is what makes a
one-pane session answerable: the tree emits `paneIds` only while a session is split, so an array would
give back a directory attached to no id you can pass to `--target`.

Leave `shell-integration` off and the shell reports no OSC 7, so the value is the launch directory and
a later `cd` does not move it. That is the launch directory the title bar falls back to as well, though
the title bar shows a live OSC 7 cwd without testing that it exists — the field does, so the two can
differ on a directory that has been deleted under the shell.

## `exitedPanes` in `tree --json`

agwinterm keeps a pane on screen after its process exits. Its `foregroundShells` entry then reads
`null`, the same as a live program other than a shell, so the rest of the node cannot say whether a
program you are waiting on has ended. A tab whose direct command is a `wsl … tmux attach` client is
the common case: when the tmux session ends, the client exits and the tab stays.

Each session node with an exited pane carries `exitedPanes`, an array of those pane ids. A session
with none omits the key. The exit is observed a moment after it happens, so poll rather than reading
it once straight after stopping a program — and poll rather than waiting on `events`: a profile
shell's exit emits a `tree` event, but a pane started with `session new --command` (the
`wsl … tmux attach` case) gains `exitedPanes` with no event to wake a listener.

The entries are pane ids, keyed like `paneCwds`, because `paneIds` is emitted only while a session is
split. An unsplit session's pane id is usually the session id, but not once its original pane has been
closed out of a split, so match against the `paneCwds` keys or treat any entry on an unsplit session
as its one pane.

## `session tint`

Colours a session's name in the sidebar:

```
agwintermctl session tint <red|orange|yellow|green|blue|purple|gray|clear|#rrggbb> [--on name] [--target ID]
```

The colour survives a relaunch and a close→reopen, and reads back from `tree --json` as `tint` on
the session node, with `tintOn` naming the surface it paints. An untinted session omits both keys,
and `clear` removes them rather than storing a colour that means no colour. The word is normalized,
so `PURPLE` and `purple` are the same request; anything outside the list is refused and leaves the
existing tint alone.

A `#rrggbb` hex is accepted anywhere a name is, with the `#` optional and the case irrelevant, and
is stored and read back as lowercase with the `#`. It must carry exactly six digits: `#abc` is
refused rather than expanded. A named colour is re-picked for the sidebar's own luminance, since
the hues that read on a dark background wash out on a light one; a hex is the literal colour asked
for and does no such thing, so one chosen against a dark sidebar can read poorly against a light
one.

The reply names the colour requested. The write itself is queued onto the UI thread, while `tree` is
answered on the pipe thread, so a `tree` that arrives before that queue drains still reports the
session as it was: in the same breath on a control connection held open, and — rarely, when the UI
thread is busy saving state, painting or spawning a session — from a separate
`agwintermctl tree --json` started right after the verb returned. Read it again rather than take the
first read as final.

The vocabulary is a subset of agterm's verb of the same name, so a caller written for agterm can
drive both terminals as long as it stays inside this list: agterm also has `teal`, `pink`, `brown`,
`indigo` and `mint`, which agwinterm deliberately does not take. `gray` is spelled the same way
in both, and neither accepts `grey`. The two also differ on `--on`: agterm paints the icon, the
name or both and defaults to the icon, while agwinterm accepts only `name`.
Passing `icon` is refused with its reason rather than accepted and ignored, because the two
per-session marks in this sidebar are already spoken for — the left gutter carries the flag marker,
and the status dot is rewritten by the agent status hooks on every tool call, so a colour put there
would be overwritten within seconds.

While a row is held under the pointer it is drawn in the washed-out drag colour instead of its tint,
which is what marks it as moving. The stored colour is untouched, so a session keeps its tint
through a reorder and through a move to another workspace.

## `version`

Prints two greppable lines: the `cli` that ran (version and its resolved path — several
`agwintermctl.exe` can coexist off `PATH`) and the `app` that answered (version and pipe). It exits 0
and still prints the `cli` line when nothing is listening, which is the case it exists for. `--json`
gives the machine-readable form.

## `session type --stdin`

Takes the text from standard input as bytes, so quotes, newlines, runs of spaces and a leading `--`
arrive intact: the argv form re-joins positionals with one space and the option parser eats a leading
`--`, both silently.

- Exactly one trailing newline is dropped (the one the shell adds), so end with two to press Enter.
- Invalid UTF-8 is refused with its byte offset and nothing is sent.
- `--stdin` beside positional text or `--select` is refused as ambiguous.
- There is no `quick type` verb: the quick terminal is a pane whose id starts with `quick:`, so it is
  `session type --stdin --target quick:`.

`session write` is display-only: the program's next repaint, or any pane resize, paints over what it
wrote.

## `session overlay`

`open --size-percent N` and `resize --size-percent N` take 1..100 and **refuse** anything else,
naming the value and the range. `0`, `150` and `sixty` used to open a full-screen overlay and report
success; now nothing opens and `ok` is false. Omit the flag for the full content region.
`resized N%` is always the N that was asked for.

The verb's other failures are refusals too:

- `open` with no command;
- `open` and `resize` whenever no session resolves (a `--target` that matches nothing, or no target
  and no active session);
- a `close` whose `--target` names nothing;
- `open`, `close` and `resize` without `--pane` whose `--target` names one pane of a split session (a
  session-wide overlay covers the whole session — the refusal names the session id to pass instead,
  and `--pane left|right` is how one pane is named);
- `resize` with no overlay open.

The pane form has its own, each starting with agterm's phrase:

- `pane not visible` (`--pane right` on a one-pane session);
- `pane overlay already open` (a pane slot never silently replaces — the session-wide slot still
  does);
- `no overlay` (`copy` / `text` / `result` on an empty slot), `no selection`;
- `overlay still running` / `no overlay result` (`result --pane`);
- a `--pane` word other than exactly `left`/`right`, a `--target` pane id naming the other side than
  `--pane`, `--pane` with `--size-percent`, and `resize --pane` are refused with nothing sent (a pane
  overlay is always full-pane).

Not refusals:

- `close` stays `ok` when the session resolves and has no overlay, or when the target is absent,
  empty or `active` while nothing is active — there is nothing to close, and nothing is what you
  asked for.
- A `resize` whose reply says the window did not run it within 15 s is still queued and may land
  later.
- `open --block` answers the outcome of the overlay it opened: `closed` when that overlay was closed
  or replaced first, `exit 1` also when its program could not be started at all, and `ok:false` with
  the status unknown when the window closed under it. A blocking open closes its pane as it replies,
  so to tell a program that could not start from one that ran and failed, open with `--wait` instead,
  poll `overlay result` for its `exit N`, read the pane by the id the open returned, and close it by
  that id — a close whose overlay is already gone is refused, which is the same end state.

`overlay result` stays one value per window, written by whichever session's session-wide overlay
exits next. `result --pane left|right` (or `result --target <pane overlay id>` while that overlay is
up) is that slot's own `exit N`, and a pane overlay's exit never writes the window-wide value.

## `session restore`

Replies `{action, pane, session}` instead of the word "pinned".

- `pane` is the pane the target resolved to: a session name lands on its focused pane; a session id
  on the pane that carries that id while one does (pane 0 of a fresh session, either side after a
  `session swap`), and on the focused pane while none does, i.e. once the carrier was closed by any
  path — exactly as `session type` does.
- `action` is `pinned` or `cleared` (`none` clears).
- The target is mandatory, because a pin outlives whatever pane is active now.
- `tree --json` reads the pins back as `restoreCommands`, an object keyed by pane id that lists only
  pinned panes.

## `session.bind` from a SessionStart hook

`install hooks` makes the `SessionStart` hook of Claude Code, Codex and Devin send
`{"cmd":"session.bind","target":"<pane>","args":{"agent":"claude|codex|devin","resume":"<session id>","cwd":"<dir>","pid":<hook pid>}}`.
Devin's event has no `cwd`, so its hook sends `DEVIN_PROJECT_DIR`, the project root Devin runs in.
The reply `binding` means the report was well formed and the pane exists. The rest happens after it:
agwinterm walks the process tree up from `pid` to the agent, refuses a run nested under another agent
(a `claude -p`, `codex exec` or `devin -p` started from an agent's tool shell inherits the pane's id),
refuses a `devin -p` run in the pane itself (and a Devin whose command line cannot be read), keeps the
agent's permission and sandbox flags, and stores the resume line for the pane's shell. The hook waits
for the reply because the walk starts at its own process.

- The outcome is a `bind` event in `events`: `bound: <the stored line>` or `ignored: <why>`, with the
  processes the walk visited.
- An unknown agent, a session id that is not 1-128 letters, digits, `-` or `_`, or a missing `pid` is
  refused and binds nothing.
- `session.bind` with `agent` alone keeps its old meaning: that string is the relaunch command, and
  `none` clears it.

## `restore capture`

`restore capture [--target ID]` fills the captured-command slot of every real pane (or of one)
**now** and saves, and replies per pane with what it found. Before this verb the capture ran exactly
once, on a clean quit, which is the one exit a crash, a `Stop-Process`, a power cut or a missed update
never reaches, so the restart that most needed the command was the restart guaranteed to have none.

- A pane's `captured` is the command line its shell is running, or `null` when the shell has no child
  worth restoring (the shells on `restore-denylist.conf` never count). Null is written too: a fresh
  capture replaces an older checkpoint.
- The reply's `replayOnRestore` is the `restore-commands` setting, off by default. The capture always
  happens; the typing-back at restart only happens when that is on, so a script that wants the replay
  checks the flag rather than assuming.
- It takes one process query for all panes, so allow seconds, not milliseconds.
- An unknown target, an empty one (`--target ''` — only an OMITTED target means every pane), a
  scratch/overlay/quick pane, or a query that fails is refused and nothing is written.
- One refusal leaves something behind and says so — "captured into memory but the state file could
  not be written": the slots are filled (`tree` shows them), but this save did not put the new
  checkpoint on disk. An earlier checkpoint may remain; fix the state directory and capture again.
- `tree --json` reads the slots back as `capturedCommands`, keyed by pane id like `restoreCommands`.

## `session context` and `session rename`

`session context "<text>"` sets one line of **what a session is for**, shown dimmed after the name in
the title bar and the sidebar row and on the session palette's second line, where a name has to stay
short. `sidebar-context = false` drops the sidebar half without clearing the value, leaving the other
two surfaces as they are. It survives a restart and an undo-close, and `tree --json` carries it as
`context` on the session node, so an agent that sets it when it starts a task leaves a note every
other agent can read.

- It is one line by rule: a newline, tab or other control character is refused rather than drawn (the
  control-byte class from #213), blank is refused, and more than 200 characters is refused because
  the ceiling is the width of the row, not a storage limit.
- `--clear` removes it, and `--stdin` takes it as bytes the way `session type --stdin` does.
- The reply `{session, context}` is the value **in effect** after the write, read off the session
  rather than echoed from the request.

`session rename <name>` is its neighbour: the short custom name, same target resolution, and the two
survive each other (renaming does not clear the context).

`session rename --clear` drops the custom name, and the session goes back to following its program —
the display name below. A name beside `--clear` is refused as two sources for one field, and the reply
is `{session, name:null}`. Every other per-session write already had a release — `session context
--clear`, `session status idle`, `session restore none`, `session bind none`, `restore clear` — and a
rename was the one that could not be undone, so a name set once outlived whatever set it. Committing
the sidebar's inline rename box empty on a session row does the same clear; on a workspace row an
empty commit changes nothing.

A caller detecting support sends `{"cmd":"session.rename","args":{"clear":true}}` and reads the reply:
this build answers `{session, name:null}`, while a build without the flag refuses with the blank-name
wording, never having seen the `clear` key. The probe changes nothing either way.

## The display name

A session is labelled by its custom name, else the FOCUSED pane's program title (the string an OSC 0/2
set), else that pane's cwd basename, else `session N` — agterm's `displayName` precedence. So a shell
or an agent that titles itself, or one merely sitting in a project directory, labels itself with
nothing having to call `session rename`.

Every surface showing a short label uses it: the sidebar row, the three palettes, the Ctrl+Tab
switcher, the dashboard grid, the drag ghost, the focus toast, the UIA tree, and the inline rename's
seed — so F2 edits the text under the cursor rather than an ordinal nobody can see. The title bar
differs at the last step only: it is wide, so it shows the whole path where a row shows the last
component.

A shell's own default console title is not a program title. On Windows it is the bare exe path or an
absolute path, and a row reading `C:\…\powershell.exe` is worse than the ordinal, so those are ignored
— the test the title bar has always applied. The basename keeps agterm's pins: a root keeps its
spelling (`/`, `C:\`), a trailing separator is ignored, and an empty path falls through.

`tree --json` reports the program title as `title` on the session node, **whether or not a custom name
is hiding it** — a caller that wants to know what a session IS cannot read `name` once something has
renamed it. Absent when the focused pane has set none. The `name` field keeps reporting the STORED
name, because that is the handle `--target <name>` resolves against: a derived value there would put a
string in the tree that nothing can address.

## `session split` and `session swap`

`session split` answers the **pane id** it produced instead of the word "split", so the shell you just
asked for is addressable from the reply: `on` on an already-split session answers the existing split
pane's id and changes nothing, `off` answers the survivor's.

**To get a pane, use `on`.** The bare form is a toggle: on a session that is already split it closes
the split and answers the survivor's id — the session's own shell — so a script that asks twice ends
up addressing the pane it runs in.

- `--axis vertical|horizontal` picks the arrangement in agterm's words — vertical is left/right
  panes, horizontal is top/bottom. It is remembered for the life of the session, through `off`, and
  across a restart only while the session is still split (a collapsed session writes no axis key);
  `tree --json` carries it as `axis` on a split session.
- `session split close --target <pane>` closes **either** pane and answers the survivor's id (`off`
  can only keep pane 0); a one-pane session is refused, because `session close` is that verb.
- `session swap` exchanges the two panes and keeps the axis, the divider position, the focus's pane
  and **every id**: a swap moves panes, never ids, so a handle you hold keeps reaching the same shell
  on the other side. Its reply `{session, paneIds, focusedPane, axis}` is the tree's split block after
  the swap.

## `sidebar width`

`sidebar width [N]` reads or sets the sidebar width in device-independent pixels and replies
`{width, visible, applied}` with the width **actually in effect**, so a script compares what it asked
for with what it got.

- Outside 120..600 is refused with the range named and nothing moves (`sidebar hide` is how to ask for
  none).
- A set while the sidebar is hidden is remembered and persisted but reported `applied:false` rather
  than as a width nobody can see.
- `sidebar state` reads `visible tree 220`: visibility, mode and width.
- A `sidebar` op the app cannot do is refused instead of acknowledged (`on`/`off` are real aliases of
  `show`/`hide`).

## `session new` lands beside its caller

`session new` with no `--workspace` creates the session **in the caller's own workspace**: the CLI
sends the pane it runs in (its `AGWINTERM_SESSION_ID`), and the session goes next to it. Before, it
went to the *active* workspace, a global the UI moves on every click, so an agent creating several
sessions scattered them wherever the user had last clicked. An agent gets sessions beside itself
unless it says otherwise, and `--workspace` / `--workspace-name` are how it says otherwise.

Only a CLI with no pane identity, or one whose pane has since been closed, still lands in the active
workspace; a stale caller is not refused, because that would break a working script.
