# Building

How the apps are made: what they are written in, how the code is laid out,
and how they are tested and released. How they look and behave is in
[DESIGN.md](DESIGN.md).

## B1. Principles

1. **What decides is pure.** The part that thinks takes data and gives data,
   and knows nothing of windows, files, networks or clocks. It can be tested
   with values made up in the test.
2. **What touches the world is thin.** It turns the world into data and data
   into deeds, and decides nothing.
3. **The user's data is the user's:** plain files, in a folder they chose.
4. **Fast by design.** Nothing slow in the path of a key, nothing at all while
   idle.
5. **Few dependencies, small programs.**
6. **Agents are users too** (B7).
7. **Simple first.** No setting, layer or option before something needs it.

## B2. In what

| For | In |
|---|---|
| programs for the desktop or the terminal, on Linux only | Rust |
| apps with pages to look at, on more than one system | Flutter |
| Android | Flutter |
| small tools round it | a shell script, or Python with only its standard library |

Never a web page dressed up as an app. The newest stable release of the
language and its tools, with the version written down in the project.

## B3. The layout of a project

One repository for an app, as a workspace of small packages. Their
dependencies go one way:

```
  the app ──▶ what touches the world ──▶ core
     │                                    ▲
     └──────▶ what draws ─────────────────┘
```

| Part | Holds |
|---|---|
| `NAME-core` | the model and everything that decides. No I/O, no toolkit |
| `NAME-store`, `NAME-sys` | files, the system, other programs |
| `NAME-draw`, `NAME-canvas` | what turns the model into a picture |
| `NAME-mcp` | the app for agents |
| the app | the window, and putting it together |

- In Rust they are in `crates/`, in Dart in `packages/`, with the app in
  `app/`.
- The state has one owner. Other threads send it messages; nothing is shared
  and there are no locks.
- One file has the colours, sizes and type (10.2).
- A name says what a thing is for. An app is called by one word, in small
  letters.

## B4. Code

- **The tools decide the style.** Formatted by the language's own formatter;
  no warnings.

| | Rust | Dart |
|---|---|---|
| format | `cargo fmt` | `dart format` |
| lints | clippy with `-D warnings` | `dart analyze` with `flutter_lints`, and strict casts, inference and raw types |
| unsafe | forbidden; a package that can't do without says why | |

- Functions under 150 lines, and most far under it.
- A comment says why, not what. Every file starts with what it is for.
- An error is handled or passed on, never swallowed. A program doesn't stop
  because of something the user or the world did.
- Nothing is left in that isn't used.

## B5. Dependencies

- A new one needs a reason, written next to it.
- Its licence fits that of the app (B11). A check in CI says so.
- The lock file is in the repository, and releases are built from it.
- Copied or changed code of others lives in `third_party/`, with where it is
  from and what was changed.

## B6. Data

- **Files that can be read without the app:** Markdown, JSON, CSV, or a
  format as plain. What others already use comes before a format of its own,
  and a format of its own is described in `docs/file-format.md`.
- Many small files rather than one big one, so that a sync program can keep
  them on several computers.
- **Written whole or not at all:** to a file beside it, then put in its place.
- A file changed by another program is read again. Changed on both sides, both
  are kept.
- An index or a cache can be thrown away, and is made again from the files.
- An older file always opens in a newer app. A newer file in an older app
  isn't damaged.
- Settings are few, in one file, where the system keeps them.

## B7. Agents

- Everything the app can do has a command with a name (9.1's `:`), and an
  agent can use the same commands without the window.
- An app with data of the user's brings an MCP server, `NAME-mcp`.
- **An agent's change is marked as its own and can always be undone,** or it
  is a proposal the user accepts. Which of the two is the app's choice.
- What is private is kept from agents, and they are told that it is.
- The repository says in `AGENTS.md` or `CLAUDE.md` how to work in it, and
  that it follows this constitution.

## B8. Tests

- **One command checks everything:** format, lints and all tests. The README
  names it. It runs without a desktop, a network or anything of the user's.
- What decides is tested most. What reads others' formats is tested on real
  samples, with everything personal taken out.
- What draws is tested by what is in the picture, not pixel by pixel.
- A bug first gets a test that shows it, then the repair.
- What a user feels is measured on a release build: starting, opening, a key,
  scrolling. The numbers are written down, and a change that makes them worse
  is a bug.

| | At most |
|---|---|
| from key to picture | 16 ms |
| a window that opens | 300 ms |
| work while idle | none |

## B9. Privacy

- No accounts, no telemetry, no advertising, no reports sent by themselves.
- The network only for what the user asked for or set up. The README lists
  what the app fetches, and from where.
- Never a password, a key, a personal file or a real name in the repository,
  also not in tests and screenshots.

## B10. Writing it down

| File | Says |
|---|---|
| `README.md` | what it is, its principles, how to install, build and check it |
| `docs/architecture.md` | how the code is laid out, and why |
| `docs/file-format.md` | the files it keeps |
| `docs/adr/NNNN-title.md` | one decision: status, context, decision, consequences |

- In plain English, as in DESIGN 8. An app's name is explained in the first
  line.
- A decision that would be asked about later gets an ADR. One that is replaced
  stays, with a link to the new one.
- The documentation changes in the same commit as the code.

## B11. Licence

Apps are under **MIT or Apache-2.0**, at the user's choice, with both texts in
the repository. What they bring along has to fit:

- **Libertinus** is under the Open Font License. Its text comes with the
  fonts.
- **Papirus** is under the GPL-3.0. An app that brings icons of it keeps them
  as SVG in a folder of their own in the repository, with the text of the GPL
  and a line saying where they are from. The app says so too, where it lists
  what it is made with.
- With those icons in it, the finished package is passed on under the GPL-3.0.
  The app's own code stays under MIT or Apache-2.0. An app that takes the
  icons from the system has none of this.
- No code under the GPL is built in.

## B12. Commits and releases

- **One step, one commit,** and at each the checks pass. Its first line says
  what is different for the user, in plain words: *A new app shows without a
  restart*. No prefixes and no numbers of tickets.
- Every push is checked in CI with the one command of B8.
- **A release is a tag** `vX.Y.Z`, the same as the version in the project. CI
  builds it, tests it and puts it on the releases page with its checksum.
  Nothing is released from one's own computer.
- Actions of others are pinned to a commit, not a version.

| System | A release is |
|---|---|
| Linux | an Arch package, built from the `PKGBUILD` in `packaging/arch/` |
| Windows | a folder in a zip that runs from anywhere |
| Android | an APK for 64-bit ARM |

### Android

- **Installed from the releases page,** not from a shop. It may not need
  Google's services on the phone.
- **From Android 11 on** (API 30). Built for the newest API.
- **Signed with the app's own key,** never with the debug key, or a new
  version doesn't go over the old one. The key is kept in two places outside
  the repository; CI has it as a secret. Lost, it can't be replaced.
- The application id is a name one owns, turned round, and never changes.
- The version's number goes up by one with each release.
- Speed is measured in profile mode on a phone.

## Checklist

- [ ] The core has no I/O and no toolkit, and is where most tests are.
- [ ] One command checks everything, and CI runs it.
- [ ] No warnings, nothing unused, a reason with every dependency.
- [ ] Files are plain, described, and written whole or not at all.
- [ ] Agents have an MCP server, and what they change can be undone.
- [ ] The README says what the app fetches from the network.
- [ ] Both licences are there, and those of the fonts and icons it brings.
- [ ] A tag makes the release, on every system, signed where that is needed.
