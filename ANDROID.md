# Android

The chapter for apps on a phone or a tablet. It adds to
[DESIGN.md](DESIGN.md) and says what it replaces there. How such an app is
built and released is in [BUILDING.md](BUILDING.md) (B12).

## A1. What a phone app is

- **It does one thing well, while standing.** It is not the desktop app made
  smaller. Decide what a phone is for in this app (often reading, looking
  something up, noting something down) and leave the rest out.
- What is left out is written down in the app's documentation, with the
  reason.
- **It is the same app all the same:** the same colours, type, words and
  names for things, and the same data.
- It works without a network, and says so when something needs one.
- It opens where it was left.

## A2. The screen

- **The board runs to every edge,** also behind the status bar and the
  gesture line at the foot, with light symbols in them. Text and things to
  touch keep clear of both, and of a notch.
- The first thing seen on opening is the board, never a flash of white and no
  welcome screen.
- It works at 360 wide, upright and on its side. Turning the phone loses
  nothing: not the place, not what was typed.
- **From 840 wide there are two columns** (a tablet, a phone unfolded), as on
  the desktop. Below that there is one.
- See-through surfaces don't exist here.

## A3. Sizes

These replace the sizes in DESIGN. What isn't in the table stays as it is
there: type is still 18 and 15.

| What | Article | Here |
|---|---|---|
| a row | 6.2 | at least 48 high, the text in its middle |
| a row with a second line | 6.2 | 64: 8, the name, the line under it, 8 |
| an icon in a row | 6.2, 7 | 24, the text starts 40 from the left |
| margins of a page | 4 | 16 left and right |
| the band behind a row | 6.3 | from edge to edge of the screen |
| the line you type into | 6.4 | 48 high |
| a row of a panel | 6.5 | 48 |
| a button, a field | 6.7 | 48 high |
| a slider | 6.7 | in a row of 48, its knob 20 |
| the bar | 6.8 | 48 high, above the gesture line |

- **Nothing to touch is smaller than 48 × 48,** also where it looks smaller. A
  switch is as small as in 6.7, but its whole row can be touched.
- **The size of the text follows the phone's setting** (sp), up to twice as
  large. Rows grow along; text is never cut off at the bottom.

## A4. Touch

- **One thumb first.** What is used often lies in the lower half of the
  screen; the top is for reading.
- **What is pressed gets the raised band at once,** and loses it when the
  finger lifts. Nothing is selected at rest: 6.3's one selected thing belongs
  to a keyboard. Only what is picked keeps its band.
- The answer comes when the finger lifts, in the next frame.

| Gesture | Does |
|---|---|
| tap | do it, go there |
| long press | a panel with everything that can be done with it; in text it selects |
| drag up and down | scroll |
| two fingers | zoom, where there is something to zoom |
| back | back one step (A5) |

- **A gesture is never the only way.** What a long press offers can be reached
  by tapping as well, and there are no others to discover: no swiping a row
  away, no pulling down to refresh, no shaking.
- A label (6.6) doesn't exist here. What would be in one is in the row, or in
  the panel of a long press.

## A5. Back

Back is Escape: **one step, never more than one.** It closes the panel, then
leaves what is open in full, then goes to where one came from, and on the
first page it leaves the app. It never asks *Do you want to leave?* and never
loses what was typed. There is no back arrow on the screen.

## A6. The bar

At the foot, as everywhere (6.8). It holds the few places the app has, as
words: *library · search · contents*. The one that is open has the full colour
of the text, the others are dim. Five at most, and only words that fit.

- On a page to read, it goes when one scrolls down and comes back when one
  scrolls up or taps the page. At once: it doesn't slide.
- No menu behind three lines, no floating round button, no tabs at the top,
  no bar at the top with the app's name.
- What a page is called is a heading (6.1) on the page itself.

## A7. Panels

- A panel (6.5) lies at the foot, the whole width, as high as it needs and
  80 % of the screen at most. It scrolls inside when it holds more.
- It closes with back and with a tap beside it.
- A full page is better than a panel for anything one types into.
- There are no messages that pop up and go by themselves. What happened is
  shown in the place where it happened, with *undo* beside it if it can be
  undone.

## A8. Icons

- **Words first.** On a phone there is less to find at a glance, and the
  theme of the desktop isn't there.
- Where an icon helps: **Material Symbols, Sharp,** weight 400, not filled, in
  one colour, the text's or dim. They are square like the rest, and free to
  ship (Apache-2.0). Ship only the ones that are used.
- Papirus (D5) is never shipped in an app: its licence (GPL-3.0) doesn't go
  with that of the apps (B11).
- Other apps are shown with their own icon, from the system.
- **The app's icon:** its own drawing on the board's colour, for the system to
  cut to any shape: all that matters within the middle circle of 66 of its
  108. Also in one colour, for phones that tint their icons.

## A9. Typing

- The keyboard on the screen is the right one for the field: numbers for a
  number, an address for an address. Its Enter key says what it does.
- The line that is typed into stays in sight above the keyboard, with the
  first things it finds.
- A field gets the keyboard by itself only on a page that is for typing, such
  as search.
- **With a real keyboard attached** the keys of 9.1 work.

## A10. Behaviour

- **No animations here either:** no sliding between pages, no ripples, no
  stretching at the end of a list. The one thing that moves is what a finger
  moves, and a list that is thrown runs out as the system does it.
- **It costs no battery while it isn't looked at.** Nothing runs in the
  background unless the user asked for it (a recording, a download), and then
  a notification says so and can stop it.
- A page scrolls without a hitch at the full speed of the screen, on the phone
  itself and with the heaviest data there is.
- It takes part in *share*, both ways, where that makes sense: text, links and
  files.

## A11. Asking for access

- As little as it can do with. Every permission stands in the documentation
  with its reason.
- It is asked for when it is needed, not on opening, after one sentence that
  says why.
- Refused, the app works on without it, says what is missing, and doesn't
  ask again by itself.

## A12. Notifications

Rare: only for what the user asked to be told, or what goes on without them.

| Kind | Channel | Sounds |
|---|---|---|
| something that goes on | *Running* | no |
| something that is done or asks something | *Done* | as the user set it |
| something urgent | *Urgent* | yes |

An app has only the channels it uses, under these names. Its small symbol is
the app's icon in one colour. Tapping a notification goes to what it is about.

## Checklist

- [ ] It says what it leaves out, and why.
- [ ] Nothing to touch under 48 × 48; what is used often is in the lower half.
- [ ] Right at 360 wide, on its side, on a tablet, and with text twice as
      large.
- [ ] Back goes one step from every place, and nothing typed is lost.
- [ ] Every long press has a way by tapping.
- [ ] No ripple, slide, fade, stretch, message that goes by itself or bar at
      the top.
- [ ] No white flash on opening. The board runs behind the system's bars.
- [ ] Works in flight mode, and with every permission refused.
- [ ] Tried on a phone, not only on the computer.
