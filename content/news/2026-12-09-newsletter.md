---
title: "Neovim 0.13: Multicursor, Remote-SSH, vim.async"
date: 2026-12-09
category: newsletter
url: /news/release-0.13/
---

<img src="/images/2026/excalibur-sheath.jpeg" title="Queen Morgana Loses Excalibur His Sheath — Howard Pyle" style="display: block; width: 70%; margin: 0 auto 1rem">

Announcing Nvim 0.13, our most featureful, reliable, nimble, and comfortable release ever.

The monumental [0.12 release](https://neovim.io/news/release-0.12/)
introduced `vim.pack`, `:restart`, and `:connect`. But 0.13 has 2x more of
[everything](https://neovim.io/doc/user/news-0.13/), in half the (calendar)
time.

# Exoplexus

Neovim endeavors to be a maximally flexible and useful item: the [HHGTG](https://en.wikipedia.org/wiki/The_Hitchhiker%27s_Guide_to_the_Galaxy)
towel, the office "productivity tooling", the Usenet "hacker's spellbook". What
you now call an "AI harness" or "worktree multiplexer" is an updated form of the
HCI prototypes gestured at by the Smalltalk IDE, and Unix-as-IDE. An
"Exoplexus", an external nervous system. So you can do stuff with your computer.

<img src="/images/2026/shh.jpg" alt="shh" style="float: right; margin: 0 0 0.5rem 1rem; width: 50%">

Yes, "like Emacs", if that implies a holistic, *reflective* system with a small
number of concepts that work well together. Yet also *unlike* Emacs, in that
Nvim aspires to be "multiplayer": heterogeneous UIs, many running instances,
connecting, sharing state, shelling out.

Neovim 0.13 exudes this *connective* and *reflective* duality.

# Connective

Nvim's client-server architecture is powerful and central; even the [builtin
TUI](https://x.com/Neovim/status/1609952832526090240) is just a UI client.
But for users, capabilities don't really "exist" if they aren't ergonomic.

## :connect

<img src="/images/2026/connect.png" alt=":connect menu" style="float: right; margin: 0 0 0.5rem 1rem; width: 55%">

Now `:connect` makes it super easy to connect to any Nvim. It discovers
Nvim instances and [remote-ssh](https://neovim.io/doc/user/gui/#remote-ssh) hosts
automatically. It works with [:restart](https://neovim.io/doc/user/gui/#%3Arestart).
`:detach!` tells Nvim to continue running if the UI closes unexpectedly ("tmux
mode"). Just run `:connect` to reattach.

And the building blocks are available for plugins: `serverlist{info=true}`,
`v:startreason`, `v:useractive`, etc. Try `:FzfLua serverlist` if you use
[fzf-lua](https://github.com/ibhagwan/fzf-lua).

{{< youtube id="kSWB59cAhdk" title="demo" >}}

## vim.async

[vim.async](https://neovim.io/doc/user/lua-async/#vim.async) provides
coroutine-based, Lua-idiomatic [structured concurrency](https://github.com/neovim/neovim/issues/19624).
Scripts can use it to chain callbacks, wait for multiple processes, handle
errors and cancellations. And it works with stdlib features such as
`vim.system()` and `vim.net.request()`.

Unlike JS async/await, functions aren't "flavored": any function can await
within a task context. Cancellation is built-in, there is no AbortController.
`Task:wait()` blocks, and users can interrupt it by `CTRL-C`.

Try it: paste this code into a buffer and run `:%lua` ...

```lua
--- Simulates a slow download.
local function fetch(name, ms, fail)
  vim.async.sleep(ms)
  if fail then
    error(('%s: connection refused'):format(name), 0)
  end
  return ('%s: done in %dms'):format(name, ms)
end

local main = vim.async.run(function()
  for _, job in ipairs({ { 'a.txt', 500 }, { 'b.txt', 1000, true }, { 'big.zip', 60000 } }) do
    -- Multiple concurrent downloads. pawait() handles failure.
    vim.async.run(function()
      local ok, result = vim.async.pawait(vim.async.run(fetch, unpack(job)))
      vim.print(('%s %s'):format(ok and 'ok  ' or 'FAIL', result))
    end)
  end
  -- `main` finishes when all of its children finish.
end)

vim.print('downloading... (CTRL-C to cancel)')
local ok, err = main:pwait()
if not ok then
  -- CTRL-C closes `main` and its children.
  main:close()
  main:pwait() -- Wait for cleanup.
  vim.print(('cancelled: %s'):format(err))
end
```

# Reflective

All user actions emit [CmdAtom](https://neovim.io/doc/user/repeat/#excalibur)
events. This is a deep upgrade to the input subsystem, [unique to Nvim](https://x.com/justinmk/status/2091269068489707825).
It allows you to [*repeat anything*](https://neovim.io/doc/user/repeat/#motion-repeat).
And it provides the basis for [multicursors](#multicursor).

<video src="/images/2026/repeat-anything.mp4" autoplay loop muted playsinline aria-label="repeat anything"
  style="display: block; width: 80%; margin: 0 auto 1rem"></video>

## Multicursor

<img src="/images/2026/multicursor-more-cursors-meme.png" alt="multicursors meme" style="float: right; margin: 0 0 0.5rem 1rem; width: 40%">

Think of [multicursor](https://neovim.io/doc/user/repeat/#multicursor) as "super
marks" or "semantic macros". Define a set of marks (cursors), then your actions
cascade to those positions as `CmdAtom` steps (structured, unlike a macro's
stream-of-bytes).

To try it, just hit `Q` (or ctrl-click) to place cursors. Then do something in
normal, visual, or insert mode. Use [zq](https://neovim.io/doc/user/repeat/#zq)
to place lots of cursors. When you're done, hit `CTRL-L`. Navigate cursors with
`]C`, restore them with `gQ`.

And the [API](https://neovim.io/doc/user/repeat/#mcursor-api) is simple: just
add or remove extmarks in the `nvim.multicursor` namespace. There is deep
flexibility, and users have posted [their own multicursor extensions](https://github.com/neovim/neovim/discussions/categories/show-and-tell?discussions_q=category%3A%22Show+and+tell%22+label%3Amulticursor).
For example, mappings can add/remove cursors *during multicursor*.

<video src="/images/2026/multicursor-align.mp4" autoplay loop muted playsinline
  aria-label="multicursor align extension" style="display: block; width: 80%; margin: 0 auto 1rem"></video>

# Editor

To make Nvim feel more consistent and alive, we build on common concepts, and
drop special cases, so features feel interconnected and rewarding.

## cmdwin

[cmdwin](https://neovim.io/doc/user/cmdline/#cmdwin) is an old source of pain in
the Vim codebase, because it tries to support "nesting" of the editor itself.
Besides the fragility of scattered special cases, this limited the cmdwin
behavior. For example if you open the cmdwin (`q:`) then try to go to another
window, you'll see error `E11`. And that affects plugins, which *also* need
special handling for cmdwin.

But there's actually no real reason for any of that. So Nvim 0.13 redesigns
cmdwin, and drops the limitations: it's just a buffer in a window. And because
it's implemented in Lua, it is easy to expose as a potential building block for
plugins. It didn't take long to notice that
[Ex-mode](https://neovim.io/doc/user/intro/#Ex-mode) could be
[implemented](https://github.com/neovim/neovim/pull/40991) with cmdwin, which
then makes Ex-mode itself more flexible and useful...

## vim.ui.select()

All builtin "picker" menus (`:browse`, `:recover`, `:tselect`, `z=`) delegate to
`vim.ui.select()`. So if you have a picker UI like fzf-lua, that third-party UI
will be activated by those builtin commands.

## dir.lua

<img src="/images/2026/dir-icons-statuscolumn.jpg" alt="dir.lua extension" style="float: right; margin: 0 0 0.5rem 1rem; width: 30%">

netrw was replaced by a [very small 🤏 script](https://github.com/neovim/neovim/pull/39723),
which we have lovingly named "dir.lua". To see it in action:

    nvim .
    :edit path/to/dir/

Users are already [extending it](https://www.reddit.com/r/neovim/comments/1ugzc40/icons_for_new_dir_plugin/),
and [:help dir-decorate](https://neovim.io/doc/user/plugins/#dir-decorate) shows
a snippet you can paste into your config. The builtin
[zip](https://neovim.io/doc/user/zip/#zip) archive browser is itself a dir.lua
extension. This kind of flexibility was not possible with netrw!

## Current directory (CWD)

Towards a workspace/project concept: [:bcd](https://neovim.io/doc/user/editing/#%3Abcd)
sets a [buffer-local directory](https://github.com/neovim/neovim/pull/33320).
Similar to `:lcd` (window-local) and `:tcd` (tab-local), except [not
"sticky"](https://github.com/neovim/neovim/issues/41210). Useful for LspAttach
and [:terminal OSC 7](https://neovim.io/doc/user/terminal/#terminal-osc7). Also
used automatically by the new [dir.lua](#dirlua) builtin.

    :bcd some/dir/

The bang variants (`:lcd!`, `:tcd!`, …) unset their scope-local CWD, which is
relevant if you want to have a more "multi-project" workflow instead of "one
Nvim per project".

## Options

`vim.o` accepts table-style values for assignment.

Lua functions [can be directly assigned](https://github.com/neovim/neovim/pull/41065)
to "func" and "expr" options.

```lua
vim.o.indentexpr = function()
  return 8
end

vim.o.omnifunc = function(f)
  return f == 1 and -1 or { 'word1', 'word2', 'word3' }
end
```

## Buffers

`'autoread'` uses file-watchers to detect external changes immediately, instead
of only on `FocusGained` and `:checktime`.

<video src="/images/2026/edit-write-progress.mp4" autoplay loop muted playsinline controls
  aria-label="file load progress demo" style="float: right; margin: 0 0 0.5rem 1rem; width: 60%"></video>

If `:write` or `:edit` is slow it emits `msg_show.progress` events.

The introduction of [vim.fs.slug()](https://neovim.io/doc/user/lua/#vim.fs.slug())
unblocks improved storage of undofiles, swapfiles, and later, terminal
scrollback (for "restart"/sessions).

## Cancel anything

CTRL-C handling is faster and more reliable in more situations
([1](https://github.com/neovim/neovim/blob/4fe31d8fbb06f3c085ede7cab8d0490978f35d2a/runtime/doc/news.txt#L370-L376),
[2](https://github.com/neovim/neovim/blob/4fe31d8fbb06f3c085ede7cab8d0490978f35d2a/runtime/doc/news.txt#L393-L394),
[3](https://github.com/neovim/neovim/blob/4fe31d8fbb06f3c085ede7cab8d0490978f35d2a/runtime/doc/news.txt#L563-L564),
[4](https://github.com/neovim/neovim/blob/4fe31d8fbb06f3c085ede7cab8d0490978f35d2a/runtime/doc/news.txt#L445-L446)).
In general, we want users to be able to "cancel anything", instead of
configuring "timeout" fields for various features.

# API

- The RPC [api-contract](https://neovim.io/doc/user/api/#api-contract) now
  supports optional parameters, which greatly reduces the cost of API evolution.
- More APIs accept binary strings instead of (only) array-of-lines for multiline
  text.
- [vim.uri](https://neovim.io/doc/user/lua/#vim.uri) is a complete URI/URL
  parsing and representation layer, which prepares the stdlib to accept URIs
  instead of ambiguous filepath strings. This also complements our work to
  improve [filepath handling](https://github.com/neovim/neovim/issues/39382) on
  Windows.
- We did significant work to clean up API naming (in a backwards-compatible way),
  so conventions are more consistent and intuitive.
- We introduced `nvim_chan_set()` to set per-channel properties such as `detach`
  and `trust`.
- [vim.pos](https://neovim.io/doc/user/lua/#vim.pos) and
  [vim.range](https://neovim.io/doc/user/lua/#vim.range) are reaching maturity,
  and will find their way into more of the stdlib.

# UI

[vim.ui.img](https://neovim.io/doc/user/lua/#vim.ui.img) displays images using
the kitty graphics protocol. We plan to generalize this in the UI protocol, for
non-terminal GUI clients.

`'wrap'` is conceal-aware, which means lines with extmark-concealed regions will
wrap "visually", the way you would expect.

![conceal-aware wrap](/images/2026/wrap-conceal-aware.jpg)

# Plugins

[vim.pack](https://neovim.io/doc/user/pack/#vim.pack) supports
[packspec](https://packspec.org/), so plugins can declare dependencies.

[:help dev-test-plugin](https://neovim.io/doc/user/dev_test/#dev-test-plugin)
documents how to use Nvim's own test framework in your plugin repo/CI.
Further work is [planned](https://github.com/neovim/neovim/issues/34592#issuecomment-6771450985)
to make this even more "turnkey".

# Architecture

Migrating business logic from C to Lua is now operationalized and routine. We
are seeing code reductions of 2x or 3x, while also improving the same features.
For example, [migrating](https://github.com/neovim/neovim/pull/37831) the `:help
local-additions` feature gained a bonus layout improvement. Thus the codebase
becomes more reliable, smaller, and more featureful, at negligible cost.

We continue to invest in the Zig build, which helped achieve our WebAssembly
(WASM) build (a GSoC 2026 [student project](https://github.com/neovim/neovim/pull/40008)).
Our [releases](https://github.com/neovim/neovim/releases) include WASM artifacts
for every commit. You can try it right now:

    curl -LO https://github.com/neovim/neovim/releases/download/nightly/nvim-wasm-emscripten.zip
    unzip nvim-wasm-emscripten.zip -d nvim-wasm
    python3 nvim-wasm/serve.py
    # Now visit http://localhost:8002 in your web browser!

WASM is a path for running Nvim in a more flexible (and controlled) way, in more
places such as smartphones, browsers, and any environment where a `nvim` binary
is not readily available.

# Whither

What next? Nvim 0.14 topics:

- libghostty, `:terminal` reflow
- variable font sizes
- Unified event/hooks system. Key to a holistic, reflective feeling.
- Redesign sessions. Important for "multiplayer", [OSC 7577](https://github.com/neovim/neovim/issues/42995).
- Security posture. `:trust` UX.
- WASM
- nvim-treeconfig
- [Namespaces](https://neovim.io/doc/user/api/#namespace), generic "tagging" + storage
- Marks: "stacks", workspace-local, unify marks+extmarks

# Thither

0.13 is the first release that feels, to me, like a finished product, with
respect to our original 2014 plans. Of course there are always more [dark
rituals](https://github.com/neovim/neovim/pull/40463) to explore. But it
finally feels like wherever we go next will be "new".

Back in 2010, the purpose of text editors was in question. [Vim](https://eclim.sourceforge.net/)
and [Emacs](https://cedet.sourceforge.net/) struggled to answer the question.
Then LSP tabled the question. And now, AI agents are raising the question again.

The times are strange, exciting, and disorienting. Editing text is less relevant
than of yore. Nvim has always occupied a niche, and intentionally so, in order to
have a clear purpose: "everything" means "nothing", so we must pick a lane and
focus on it. That benefits actors and audience.

Neovim and Emacs persist because they adopt the [capybara
approach](https://sink.io/jmk/neovimconf-2024/#why-optionality). That's
*unintentional* if only an accidental lack of people and money is impeding
a boil-the-ocean vision. For Neovim it is *intentional* in
a [moneyball](https://en.wikipedia.org/wiki/Sabermetrics) sense: doing a lot
with a little is high-leverage, and avoids [unrightable
cargo](https://blog.jetbrains.com/blog/2026/12/01/jetbrains-at-26-our-priorities/).

Like others, I'm feeling around for the best workflows and trying to decide
where to spend time. There is no such thing as equilibrium in software. Things
die if they don't move.

The project management of Nvim is in fact more work than ever. It's full-time
work, not a hobby. In order for Nvim to stay relevant, there is still another
year of design and refactoring needed. Some parts have been neglected, such as
Vim's old `:mksession` format, and that needs a redesign. AI can always produce
"something" easily, but to get good software, humans need to think carefully
about how things are done.

Stay frosty...

— Justin M. Keyes
