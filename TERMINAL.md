# Terminal

The chapter for programs that run in a terminal. It adds to
[DESIGN.md](DESIGN.md), as far as a grid of characters allows.

## T1. Colours

A program uses these by number, never by hex value, so that it follows the
terminal.

| | Normal | Hex | Bright | Hex |
|---|---|---|---|---|
| 0 / 8 | raised | `#333533` | dim | `#8a8a84` |
| 1 / 9 | red | `#d47f6e` | light red | `#dc8d7d` |
| 2 / 10 | green | `#8fae7e` | light green | `#a8c497` |
| 3 / 11 | yellow | `#d4b86a` | light yellow | `#e3cc8a` |
| 4 / 12 | blue | `#7f9fb8` | light blue | `#9bb6cc` |
| 5 / 13 | pink | `#b08aa8` | light pink | `#c5a3bd` |
| 6 / 14 | teal | `#7fa8a2` | light teal | `#9bbfb9` |
| 7 / 15 | chalk | `#c8c6be` | bright | `#e6e4dc` |

The default background is board and the default text bright. A program leaves
both as they are. The light shades exist only here.

## T2. Type

Libertinus Mono at 13 pt, set by the terminal. A program has weight, slant and
capitals to work with:

| In DESIGN | In a grid |
|---|---|
| heading (6.1) | capitals with a space between the letters, over a line of `─` in 8 |
| semibold | bold |
| italics | italic |
| dot leaders (6.2) | dots with a space between them, in 8 |
| sizes, small capitals, old-style figures | none; use a line of room, bold or italic |

No symbols that need a patched font.

## T3. Parts

| Part | In a grid |
|---|---|
| selected row (6.3) | background 0 across the whole row, text 15 |
| the line you type into (6.4) | background 0 |
| what floats (6.5) | a frame of single square lines in 8 |
| bar (6.8) | one line at the foot, on background 0 |
| progress (6.7) | `━` in the text's colour, then `─` in 8 |
| the dot (6.11) | `•` in yellow or red |

Room of one column at the sides of a frame and of a selected row.

## T4. Behaviour

- **The keys are those of 9.1.** The mouse may scroll and click, but never
  takes selecting text away from the terminal.
- **Rings the bell** once when it is done or asks something. The desktop puts
  the dot on the window.
- **Sets the window's title** to what is open, then its own name.
- Draws only what has changed, all at once, without a flicker. Follows a
  change of size at once, and works in 80 × 24.
- Puts the terminal back as it was when it ends, also after a crash.
- What it prints for another program (not to a terminal) has no colours.

## Checklist

- [ ] No hex value anywhere, only 0 to 15 and the defaults.
- [ ] No symbol outside Libertinus Mono, but for the lines (`─ │ ━ ┌`), which
      the terminal draws itself.
- [ ] Right at 80 × 24 and at half a screen.
- [ ] The bell rings once when it is done, and the title says what is open.
