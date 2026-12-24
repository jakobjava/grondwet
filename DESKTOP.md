# Desktop

The chapter for apps in a window on the computer. It adds to
[DESIGN.md](DESIGN.md).

## D1. The window

- **The screen** is 1536 × 960 (1920 × 1200 at scale 1.25). Draw at the real
  scale, or it is blurred. An app must work in half of it, 768 wide.
- **An app never draws a title bar, window buttons or a border** round its
  window.
- **Title:** what is open first, then the app: *verslag.tex – Neovim*. The
  desktop lists windows by it.
- **App id:** one, the same as the name of the app's desktop entry, or its
  icon isn't found.
- **Desktop entry:** `Name` is one word if it can be, `Comment` says in a few
  words what it does, `Icon` is the app's own or one from the theme.

## D2. See-through

| How solid | What |
|---|---|
| 70 % | the board's colour over the wallpaper, under everything |
| 80 % | windows that aren't focused |
| 85 % | the focused window, the desktop's bar |
| 100 % | a fullscreen window; labels, panels, menus, notifications |

- The desktop makes windows see-through, not the app: an app that does so as
  well gets it twice. It paints its background solid (5).
- A part of the desktop that draws itself see-through does so with its
  background only. Its text is always solid.
- So the contrast in use is lower than on paper. Check an app while its window
  isn't focused, over a bright wallpaper.

## D3. The page

| What | Size |
|---|---|
| margins of a page that fills the screen | 72 left and right, 56 above, 48 below |
| two columns | the left one gets 54 % of the width; 72 between them |

The bar (6.8) reaches into both corners, where a pointer lands by itself.

## D4. Keyboard and mouse

- **The keys are those of 9.1.** Everything can be done with them.
- Everything shown can be clicked too. A right click shows what can be done
  with a thing, the wheel scrolls, and over a level it changes it by 5 %.
- What the pointer rests on has the raised band, and a label (6.6) where there
  is more to say.
- The pointer is seen only while the mouse is in use.

## D5. Icons

**The theme is Papirus-Dark.** On Linux, take an icon by its name from the icon
theme of the system. On a system without it, the app brings the icons it uses
(B11). Folders are blue. For states (7) use the theme's panel icons, and draw
them in the colour of the state.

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

## D6. Notifications

Sent over the desktop's notification service, always with an icon.

| Kind | Sent as | Shown |
|---|---|---|
| normal | normal urgency | 5 s, dim frame |
| a level that was changed | category `osd`, with the hint `value` | 1.5 s, with a bar |
| needs a look | category `warning` | 5 s, yellow frame |
| urgent | critical urgency | until dismissed, red frame |

## D7. Attention

A window that is done or asks something asks to be activated. The desktop puts
the dot (6.11) on its icon.

## Checklist

- [ ] No title bar. The title names what is open first.
- [ ] The app id and the desktop entry have the same name, and the icon shows.
- [ ] Everything works from the keyboard. `?` shows the keys, and Escape goes
      back one step.
- [ ] Sharp at scale 1.25, right at 768 wide, readable while not focused.
- [ ] On Linux, icons come from the theme by name.
