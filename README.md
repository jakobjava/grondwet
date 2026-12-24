# grondwet

*grondwet* is Dutch for constitution: the design that all my apps follow, so
that they look, behave and speak as one.

A dark page set with care, like one from LaTeX. Libertinus, one palette with
one job for each colour, square and flat, nothing that moves, the keyboard
first, and no lag.

**[DESIGN.md](DESIGN.md)** is the whole of it: colours, type, spacing, the
parts an interface is made of, icons, words, keys and behaviour, with every
value written out.

## Using it

- **A new app:** copy the tokens (10.3) into one file of the app, and build on
  those.
- **An app that exists:** go through the checklist (11). The values that came
  before are under *Versions*.
- **An app made with an AI agent:** tell the agent in the app's `CLAUDE.md` or
  `AGENTS.md`:

  ```
  The look and behaviour of this app follow
  https://github.com/jakobjava/grondwet/blob/main/DESIGN.md.
  Read all of it before any work on the interface.
  ```

## Changing it

Where an app differs from the design, the app is wrong. To change the design,
change it here first, note it under *Versions*, and then change the apps.
