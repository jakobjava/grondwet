# Design

The constitution for every app on this desktop: how it looks, how it
behaves, how it speaks. Version 1, 24 December 2026.

- **This document decides.** Where an app differs from it, the app is wrong.
- **It is complete.** Every value an app needs is in here.
- **Must** and **never** have no exceptions. Everything else may be departed
  from for a reason, written down in the app's own documentation.
- **To change the design, change it here first,** then in the apps, and note
  it under [Versions](#versions).

Sizes are logical pixels: what they are at scale 1, before the screen's
scaling. Sizes in em count from the size of the text they belong to.

## 1. Principles

1. **A dark page set with care, like one from LaTeX.** Not a dashboard, not
   a blackboard. Order comes from type: size, small capitals, italics,
   indentation, hairlines. Not from boxes, not from colour.
2. **One family of type:** Libertinus.
3. **One palette, and one job for each colour.** Most of the screen is board
   and text. A colour always means something.
4. **Square and flat.** Never rounded corners, shadows, gradients or blur.
5. **Nothing moves.** Never an animation. Things appear and disappear at
   once.
6. **No lag.** The answer to a key is in the next frame.
7. **The keyboard first, with vim's keys.** The mouse can do everything too.
8. **Icons to find things by,** never as decoration.
9. **Short first, everything on request.** Show what matters; the rest is
   one key away.
10. **One look.** Dark, without themes, accents or a light version.

## 2. Colour

### 2.1 The palette

These and no others.

| Name | Hex | Its job | Contrast on board |
|---|---|---|---|
| board | `#262827` | the background of everything | |
| raised | `#333533` | the selected row, fields, buttons | |
| rule | `#535551` | hairlines, the empty part of a slider | 2.0 |
| dim | `#8a8a84` | off, frames, dot leaders, secondary text in a window | 4.3 |
| chalk | `#c8c6be` | quieter text in a window | 8.7 |
| bright | `#e6e4dc` | text in a window | 11.7 |
| white | `#ffffff` | text over a picture | 14.8 |
| red | `#c9705f` | error, urgent, failed, removed | 4.2 |
| yellow | `#d4b86a` | needs a look: warnings, modes, search matches; a switch that is on | 7.7 |
| green | `#8fae7e` | OK, added, can be run | 6.0 |
| blue | `#7f9fb8` | places: folders, files | 5.3 |
| teal | `#7fa8a2` | links | 5.7 |
| pink | `#b08aa8` | literal values: numbers, results | 5.0 |

Raised is chalk laid 8 % solid over the board, and rule is chalk at 28 %.
Where the ground isn't the plain board (over a picture, say) draw raised
that way, as chalk at 8 %: the solid colour would be a dark bar there.

### 2.2 Text

| Where | Main text | Less important |
|---|---|---|
| in a window, on the board | bright | chalk, smaller or italic |
| over a picture or wallpaper | white | smaller or italic, **never** grey |
| on yellow, red or bright | board | |

- **Headings have the full colour of the text.** Never dim.
- **Dim text only for what nobody has to read:** line numbers, comments, a
  command that can't be used now, the tabs that aren't open. Windows are
  see-through, so its contrast in use is lower than in the table.
- Never a colour just to tell things apart. Use a word, an icon or a place.
- A colour never carries the meaning alone: the icon, the word or the shape
  says it too.

### 2.3 States

| State | Looks like |
|---|---|
| selected, or under the pointer | a raised band behind it; the text stays as it is |
| focused, current | semibold |
| today | a raised band |
| on | an icon in the text's colour; a switch in yellow |
| off | dim |
| can't be used now | dim |
| a mode that is on | yellow |
| warning | yellow |
| urgent, failed | red |
| wants a look | a dot on its icon: yellow when something is done or asks a question, red when it is urgent |
| selected text | reversed: board on bright |
| a button held down | reversed: board on bright |
| search match | board on yellow |
| misspelt | a red wavy line under it |

Levels turn yellow and then red where it starts to matter: a battery at 15 %
and 5 %, a processor at 80 °C and 90 °C, a limit used for 70 % and 90 %.

### 2.4 Code and files

The one place where colour sorts by kind.

| Code | Colour | | Files in a listing | Colour |
|---|---|---|---|---|
| keywords, imports | blue | | folders | blue |
| functions, macros, attributes | teal | | links | teal, broken ones red |
| types, modules | yellow | | programs | green, bold |
| strings | green | | source code | green |
| numbers, constants | pink | | documents | yellow |
| comments | dim | | pictures, sound, film | pink |
| variables, operators | text | | archives | red |

In a diff: added green, changed yellow, removed red.

### 2.5 The terminal's colours

A program in the terminal uses these by number, never by hex value.

| | Normal | Hex | Bright | Hex |
|---|---|---|---|---|
| 0 / 8 | raised | `#333533` | dim | `#8a8a84` |
| 1 / 9 | red | `#c9705f` | light red | `#dc8d7d` |
| 2 / 10 | green | `#8fae7e` | light green | `#a8c497` |
| 3 / 11 | yellow | `#d4b86a` | light yellow | `#e3cc8a` |
| 4 / 12 | blue | `#7f9fb8` | light blue | `#9bb6cc` |
| 5 / 13 | pink | `#b08aa8` | light pink | `#c5a3bd` |
| 6 / 14 | teal | `#7fa8a2` | light teal | `#9bbfb9` |
| 7 / 15 | chalk | `#c8c6be` | bright | `#e6e4dc` |

Default background board, default text bright. The light shades exist only
here.

### 2.6 Paper

A document stays as it is printed: dark on white, also in a dark app. The
frame round it is the board. What the app draws on the paper uses:

| Name | Hex | For | Contrast on white |
|---|---|---|---|
| paper | `#ffffff` | the page | |
| ink | `#262827` | text, the caret, the ring round what is picked | 14.8 |
| paper grey | `#6f6f69` | dates, notes in the margin | 5.1 |
| paper red | `#b4513f` | removed, wrong | 5.0 |
| paper yellow | `#8a6d1f` | needs a look | 4.9 |
| paper green | `#4f7a3f` | added | 5.0 |
| paper blue | `#3f6685` | places | 6.1 |
| paper teal | `#3f6f69` | links | 5.7 |
| paper pink | `#7e5574` | literal values | 6.1 |

Search matches: yellow `#d4b86a` at 45 %, like a highlighter. Selected text:
paper blue at 22 %. Colours the user picks for their own work (ink, pens,
plots) are theirs.

## 3. Type

### 3.1 The family

- **Libertinus Serif** for the interface.
- **Libertinus Mono** for code and the terminal. It has a single style; bold
  and slanted are drawn from it by the computer, and that is fine.
- **Libertinus Sans** only for a user's own text in a document, and for
  programs that ask for a sans-serif.
- Bold in the serif is **Semibold** (600), never Bold (700).
- Never another family. An app that also runs on other computers carries the
  fonts with it (they are under the Open Font License).

### 3.2 Styles

| Style | Size | Row | Set in | For |
|---|---|---|---|---|
| body | 18 | 27 | regular | running text, rows |
| small | 15 | 21 | regular | summaries, folders, labels, dates |
| heading | 18 | see 6.1 | small capitals, letterspaced 0.1 em | the parts of a page |
| chapter | 18 | 27 | semibold | groups; what is focused |
| line | 24 | 40 | regular, lining figures | the line you type into, a page's title |
| result | 30 | 48 | regular, lining figures | one number that is the answer |
| day | 34 | 46 | regular | the one big word of a page |
| code | 13.5 | 21 | Mono, lining figures | code inside an interface |

Body and small do nearly everything. Before adding a size, try italics,
semibold or small capitals. For programs that count in points: 18 is
13.5 pt, 15 is 11.25 pt (1 pt is 1⅓). The terminal is Mono at 13 pt.

### 3.3 How to use them

- **Small capitals** for headings, with the font's own features `smcp` and
  `c2sc`, so capitals become small too and `NOS` is as even as `Open`. Never
  capitals made smaller. Without letterspacing they name a kind: the app at
  the end of a row, `week 48`.
- **Italics** for what is said about something rather than the thing itself:
  the count beside a heading, an artist, *3 h ago*, an empty list.
- **Semibold** for what is focused and for the names of groups. Nothing else.
- **Figures** are old-style (`onum`, `pnum`) in running text, and lining and
  of one width (`lnum`, `tnum`) where numbers are read or compared: the time,
  percentages, results, columns, what is typed.
- **Roman numerals** number groups (I, II) and workspaces or tabs (i, ii).
- Never underline, except a link inside running text.
- Text that doesn't fit ends in an ellipsis. It never shrinks.
- Set left, never justified. Numbers in a column are set right.

## 4. Space

| What | Size |
|---|---|
| margins of a page that fills the screen | 72 left and right, 56 above, 48 below |
| margins of anything smaller | at least 16 |
| two columns | the left one gets 54 % of the width; 72 between them |
| between the parts of a page | 34 |
| between groups in a list | 12 |
| hairline | 0.8 to 1 wide, in rule |
| frame round what floats | 1 wide, in dim |

- **Line things up.** Numbers, icons and titles each have a column of their
  own, also in a row that has no icon.
- **Anchor a page at its top and its foot,** so nothing floats in the middle.
- **Gaps are equal as seen:** measured from ink to ink, not between the boxes
  of icons with empty edges.
- **Text is at most 720 wide** where it is read as sentences.

## 5. Surfaces

| How solid | What |
|---|---|
| 70 % | the board's colour over the wallpaper, under everything |
| 80 % | windows that aren't focused |
| 85 % | the focused window, the desktop's bar |
| 100 % | a fullscreen window; labels, panels, menus, notifications |

- **An app paints its background solid.** The desktop makes windows
  see-through; an app that does so as well gets it twice.
- A desktop part that draws itself see-through does so with its background
  only. Its text is always solid.
- Never blur what is behind, and never darken the screen behind a dialog.
- **An app never draws a title bar, window buttons or a border** round its
  window.

## 6. Parts

### 6.1 Heading

Small capitals over a hairline across the whole column. At the right what is
worth knowing at a glance (a count, a source, an age), small and italic.

```
OPEN ─────────────────────────────  5 windows
```

| From the top of the heading | |
|---|---|
| its text | 0 to 24 |
| the hairline | 26 |
| the first row | 36 |

### 6.2 List

- A row is 27 high. An icon is 22, and the text starts 34 from the left.
- **The name on the left, what is said about it on the right, dot leaders
  between them,** as in a table of contents. The right side gets the room it
  needs, the name the rest.
- Leaders are dim dots on the baseline, 0.055 em in radius and 0.55 em apart,
  starting and ending 0.6 em from the text. They stand at fixed places, so
  they line up from row to row.
- A row with a second line: the name in body, the line under it in small,
  then 6 to the next row.
- What there is no room for becomes *and 3 more*, small and italic.
- An empty list says so in one italic line: *Nothing found*.
- A list never jumps while someone types.

### 6.3 Selection

A raised band behind the whole row, sticking out 10 on both sides (8 in a
panel). Never a change of the text's colour, a bar at its side or an outline.
Exactly one thing is selected wherever the keyboard is.

### 6.4 The line you type into

A raised band 40 high, sticking out 10 on both sides, under a heading that
says what it is for: *Search*, *Rename school*. The text is 24, the caret a
line 1.5 wide in the text's colour that doesn't blink. No frame, no
placeholder, no icon. What it finds starts 20 below it.

### 6.5 Panel, menu, dialog

Solid board in a frame of 1 in dim.

| | |
|---|---|
| width | 340, or 420 when it holds sentences |
| padding | 16 |
| distance to what it belongs to, and to the edge of the screen | 8 |
| a row to click | 31 |
| groups of rows | a hairline between them, in a row of 13 |

- It opens at what it belongs to. It closes with Escape, with a click beside
  it, and with a second click on what opened it.
- It starts with a heading and, at the right, the value it is about.
- A row that opens something further is in italics and ends in `…`.
- **A dialog that interrupts is the last resort.** Ask in the place where the
  question arose.

### 6.6 Label (tooltip)

A panel as wide as its text, 460 at most, with 14 of padding at the sides and
8 above and below. The first line in body, the others in small. It shows
after 350 ms, and at once when the pointer goes on to the next thing.

### 6.7 Controls

| Control | Looks like |
|---|---|
| switch | a square frame of 34 × 18 at the right end of its row, in it a square knob of 12, 3 from the edge. On: the knob right, all in yellow. Off: the knob left, all dim |
| slider | a line 3 thick, rule for the empty part, the text's colour for the full one, a round knob of 14 in the text's colour. In a row of 38, its value above it at the right |
| one of several | a row for each; a dot of 8 at the right of the one chosen |
| progress | a line 1 thick in rule, over it one of 2 in the text's colour; the numbers at the right in small |
| button | raised, square, 31 high, 14 of padding; a dim border under the pointer; reversed while held. In a toolbar without the raised ground |
| main button | board on bright. One in a view, at most |
| field in a form | raised, square, 31 high; its border turns dim with the focus |
| tabs | the open one in the text's colour with a line of 2 under it, the others dim |
| scrollbar | 6 wide, square, dim, without a track or arrows |

A change shows and works at once. There is no *Apply* or *Save* for a
setting.

### 6.8 Bar

Along the foot of the window or screen, the whole width, 34 high, under a
hairline. No boxes round what is in it. It reaches into both corners, where a
pointer lands by itself.

- Left: where you are. Middle: the one thing you look at most. Right: states.
- 22 between two things, 7 between an icon and its number.
- A state is an icon, with a number only where that is what one looks for.
- An app has one bar at most. In an app with modes it names the mode at the
  left, in small capitals: normal in the text's colour, any other in yellow.

### 6.9 Table

No lines between columns or rows; a hairline under the head at most. The head
in small. Words left, numbers right with lining figures. Rows of 27.

### 6.10 Pictures

Whole, never cropped, never larger than they are, with a hairline round them
in rule (a dark picture would run into the board).

### 6.11 The dot

What wants a look has a dot of 8 at the top right of its icon, or at the
right of its name where there is no icon. It goes once it has been looked at.

## 7. Icons

- **The theme is Papirus-Dark.** Take an icon by its name from the icon theme
  of the system. Folders are blue.
- **In colour** for things in a list: apps, files, actions.
- **In one colour** for states in a bar or panel: the theme's panel icons,
  drawn in the text's colour, dim, yellow or red.
- **Beside a name** in a list. **Instead of a word** only in a bar, and then
  with a label.
- Never on a heading or an ordinary button, and never an emoji.

| Size | Where |
|---|---|
| 18 | in a panel; small ones in a bar |
| 21 | states in a bar |
| 22 | in a row |
| 42 | beside two lines of text |
| 48 | in a notification |

| For | Name |
|---|---|
| any app, any file, a folder | `application-x-executable`, `text-x-generic`, `folder` |
| PDF, Markdown, LaTeX | `application-pdf`, `text-markdown`, `text-x-tex` |
| document, spreadsheet, slides | `x-office-document`, `x-office-spreadsheet`, `x-office-presentation` |
| picture, sound, film, archive | `image-x-generic`, `audio-x-generic`, `video-x-generic`, `package-x-generic` |
| notifications | `notification-inactive` |
| volume | `audio-volume-muted`, `-low`, `-medium` (from 34 %), `-high` (from 67 %) |
| Wi-Fi | `network-wireless-0` to `-100` in steps of 20, `-disconnected`, `-off` |
| Bluetooth | `network-bluetooth`, `-activated`, `-inactive` |
| battery | `battery-000` to `-100` in steps of 10, with `-charging` behind it |
| playing, paused | `media-playback-playing`, `media-playback-paused` |
| lock, sleep, log out | `system-lock-screen`, `system-suspend`, `system-log-out` |
| restart, shut down | `system-reboot`, `system-shutdown` |

## 8. Words

- **English, plain and short,** unless the app is about something in another
  language. One language in an app.
- **Say what it does for the user:** *closing the lid doesn't sleep*, not
  *Inhibit lid switch*.
- **Sentence case:** *Keep running*, not *Keep Running*.
- **A space and `…`** for what goes on or opens something further:
  *connecting …*, *Sound settings …*
- **`·` between facts** on one line: *8 h 05 left · 6.1 W*
- **A space before a unit:** *64 %*, *52 °C*, *6.1 W*.
- **Empty:** say what is so, without apology or advice: *The clipboard history
  is empty*.
- **An error** says what failed, and what to do if there is something to do.
- No exclamation marks, no *please*, no *successfully*.

| What | Written |
|---|---|
| time | 20:05 |
| date | Friday 27 November 2026; in a file name 2026-11-27 |
| week | week 48; weeks start on Monday |
| how long | 45 min, 8 h 05 |
| how long ago | 5 min ago, 3 h ago |
| a place in a recording | 2:17 / 5:24 |
| a size in pixels | 1920 × 1200 |

## 9. Behaviour

- **Nothing waits.** Draw the answer to a key first. Slow work happens in the
  background and is ready before it is asked for, if that can be. Never hang
  work on opening something or on a letter typed. The target is under 16 ms
  from key to picture.
- **Nothing runs while idle.** Draw when something has changed, not in a loop.
- **Never an animation:** no fades, slides, ripples, smooth scrolling,
  blinking or spinners. What takes a while says so in words.
- **What is shown is true.** A slider shows its new value at once; a
  connection says *connecting …* until it is there.
- **Undo instead of asking.** Ask once more only for what can't be undone,
  with the same button: *click again*.
- **Nothing gets lost.** Work is saved without being asked for, and a crash
  loses none of it.
- **What is used often comes higher** in a list that is searched.
- **An app opens where it was left.**

### 9.1 Keys

Normal and insert mode, as in vim. A key means the same in every app.

| Key | Does |
|---|---|
| `h` `j` `k` `l`, arrows | move; counts work (`3j`) |
| `{` `}`, Shift-Tab and Tab | previous, next part |
| `gg` `G` | first, last |
| Enter | do it, go there |
| `o` | open in full |
| `i` `/` | type, search |
| `:` | a command by its name |
| `dd` | delete, close |
| `yy` | copy |
| `r` | rename |
| `u` `Ctrl-r` | undo, redo |
| `?` | every key, on the page |
| Escape | back one step, never more than one |

While typing:

| Key | Does |
|---|---|
| Enter | act on the selected row |
| `Ctrl-n` `Ctrl-p`, Down and Up | next, previous row |
| `Ctrl-w` `Ctrl-u` | delete the word, everything before the caret |
| `Ctrl-a` `Ctrl-e`, Home and End | start, end |
| Escape | normal mode; what was typed stays |

- **Super belongs to the desktop.** An app never uses it.
- **The keyboard is German.** What needs AltGr there (`{ } [ ] \ | @ ~`)
  always has a second key.
- Everything can be done from the keyboard, and everything shown can be
  clicked. Things to click are at least 27 high.

### 9.2 Notifications

Only for what the user can't see already. The title says what happened, the
body the detail, always with an icon.

| Kind | Sent as | Shown |
|---|---|---|
| normal | normal urgency | 5 s, dim frame |
| a level that was changed | category `osd`, with the hint `value` | 1.5 s, with a bar |
| needs a look | category `warning` | 5 s, yellow frame |
| urgent | critical urgency | until dismissed, red frame |

### 9.3 Attention

An app that is done or asks something says so once: a program in the terminal
rings the bell, a window asks to be activated. The desktop puts the dot on
its icon. An app never takes the focus.

## 10. Fitting in

- **The screen** is 1536 × 960 (1920 × 1200 at scale 1.25). Draw at the real
  scale, or it is blurred. An app must work in half of it, 768 wide.
- **App id:** one, the same as the name of the app's desktop entry, or its
  icon isn't found.
- **Window title:** what is open first, then the app: *verslag.tex – Neovim*.
- **Desktop entry:** `Name` is one word if it can be, `Comment` says in a few
  words what it does, `Icon` is the app's own or one from the theme.

### 10.1 In the terminal

The 16 colours by number, the default background and text. Selected row:
background 0, text 15. Frames in 8, of single square lines. One status line,
on background 0. No symbols that need a patched font. Section 6 applies as
far as a grid allows: headings in letterspaced capitals, leaders of dots.

### 10.2 With a toolkit

Give the toolkit's own roles these colours, so nothing falls back to its
defaults:

| Role | Colour |
|---|---|
| window, view, header, sidebar, menu, dialog, tooltip | board |
| text on them | bright |
| card, field, button, hover, selected row | raised |
| border between areas | rule |
| border of a menu, dialog or tooltip | dim |
| accent, main button | bright, with board on it |
| error, warning, success | red, yellow, green, with board on them |
| link | teal |

Turn off: ripples, elevation, shadows, rounded corners, transitions, hover
fades, tinted surfaces, glowing focus rings, its own title bar.

### 10.3 Tokens

An app keeps its colours, sizes and type in **one** file, under these names,
and nowhere else. In CSS; the same in any other language:

```css
:root {
  --board: #262827;
  --raised: #333533;
  --rule: #535551;
  --dim: #8a8a84;
  --chalk: #c8c6be;
  --bright: #e6e4dc;
  --white: #ffffff;
  --red: #c9705f;
  --yellow: #d4b86a;
  --green: #8fae7e;
  --blue: #7f9fb8;
  --teal: #7fa8a2;
  --pink: #b08aa8;

  --paper: #ffffff;
  --ink: #262827;
  --paper-grey: #6f6f69;
  --paper-red: #b4513f;
  --paper-yellow: #8a6d1f;
  --paper-green: #4f7a3f;
  --paper-blue: #3f6685;
  --paper-teal: #3f6f69;
  --paper-pink: #7e5574;

  --serif: "Libertinus Serif";
  --mono: "Libertinus Mono";
  --sans: "Libertinus Sans";

  --body: 18px;        --body-row: 27px;
  --small: 15px;       --small-row: 21px;
  --line: 24px;        --line-row: 40px;
  --result: 30px;      --result-row: 48px;
  --day: 34px;         --day-row: 46px;
  --code: 13.5px;
  --tracking: 0.1em;   /* headings */

  --margin-side: 72px; --margin-top: 56px;  --margin-foot: 48px;
  --part-gap: 34px;    --group-gap: 12px;
  --head: 36px;        --head-rule: 26px;
  --icon: 22px;        --icon-room: 34px;   --icon-small: 18px;
  --band: 10px;        /* how far a selection sticks out */
  --panel: 340px;      --panel-wide: 420px;
  --panel-pad: 16px;   --panel-row: 31px;   --panel-away: 8px;
  --bar: 34px;         --bar-gap: 22px;     --bar-near: 7px;
}

.heading {
  font: 400 var(--body)/24px var(--serif);
  font-feature-settings: "smcp", "c2sc";
  letter-spacing: var(--tracking);
  border-bottom: 1px solid var(--rule);
}
.text    { font-feature-settings: "onum", "pnum"; }
.figures { font-feature-settings: "lnum", "tnum"; }
```

## 11. Checklist

For a new app before its first release, and for an old one to bring it up to
date.

**Colour**
- [ ] No colour outside the token file, and none in it that isn't in 2.
- [ ] None of the old values listed under Versions.
- [ ] Every colour does its own job and no other.
- [ ] No grey text that someone has to read. Headings in the text's colour.

**Type and space**
- [ ] Only Libertinus. Body and small nearly everywhere.
- [ ] Headings in the font's own small capitals over a hairline.
- [ ] Lining figures where numbers are compared, old-style in text.
- [ ] Rows of 27, icons of 22, text at 34, everything lined up.

**Surfaces and parts**
- [ ] No rounded corner, shadow, blur, gradient or animation, also in the
      toolkit's own menus, dialogs and tooltips.
- [ ] The background is solid. No title bar.
- [ ] The selection is a raised band, and nothing else.
- [ ] Icons from the theme beside things in lists.

**Behaviour and words**
- [ ] Everything works from the keyboard, with the keys of 9.1. `?` shows
      them, and Escape goes back one step.
- [ ] A key shows in the next frame. Idle means no work at all.
- [ ] Every text follows 8.

**On the screen**
- [ ] Sharp at scale 1.25, right at 768 wide, readable while not focused.

## Versions

### 1 — 24 December 2026

The first version written down. Apps made before it may still have the look
that came before:

| | Before | Now |
|---|---|---|
| board, and ink on paper | `#1d1f1e` | `#262827` |
| raised | `#2a2d2b` | `#333533` |
| rule | `#4a4c48` | `#535551` |
| main text | chalk | bright in a window, white over a picture |
| less important text | dim | smaller or italic; chalk in a window |
| headings | dim | the full colour of the text |
| icons | none, only words | Papirus-Dark beside things in lists, and in bars |
| windows | with title bars, the focused one solid | without, 85 % and 80 % solid |
