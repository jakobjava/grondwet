# grondwet

*grondwet* is Dutch for constitution: the design that all my apps follow, so
that they look, behave and speak as one, and are built alike.

A dark page set with care, like one from LaTeX. Libertinus, one palette with
one job for each colour, square and flat, nothing that moves, the quickest way
in first, and no lag.

| File | What | For |
|---|---|---|
| [DESIGN.md](DESIGN.md) | the common law: colours, type, spacing, parts, icons, words, behaviour, keys | every app |
| [DESKTOP.md](DESKTOP.md) | windows, see-through, icon names, notifications | apps in a window |
| [TERMINAL.md](TERMINAL.md) | the 16 colours, what a grid can do | programs in the terminal |
| [ANDROID.md](ANDROID.md) | touch, sizes, back, panels, permissions | phones and tablets |
| [BUILDING.md](BUILDING.md) | languages, layout of the code, data, tests, releases | every app |

An app follows DESIGN, BUILDING, and the chapter of each device it runs on.

## Using it

- **A new app:** copy the tokens (10.2) into one file of the app, and build on
  those.
- **An app that exists:** go through the checklists at the end of each file.
  The values that came before are under *Versions* in DESIGN.
- **An app made with an AI agent:** put this in the app's `CLAUDE.md` or
  `AGENTS.md`, with the chapter it needs in place of DESKTOP:

  ```
  This app follows https://github.com/jakobjava/grondwet.
  Before any work on the interface, read all of DESIGN.md and DESKTOP.md there.
  Before any other work, read BUILDING.md.
  ```

## Changing it

Where an app differs from this, the app is wrong. To change something, change
it here first, note it under *Versions* in DESIGN, and then change the apps.
