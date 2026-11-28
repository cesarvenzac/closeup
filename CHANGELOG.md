# Changelog

## 1.3.0

- **`film`'s `quality`**: `"standard"` films at 12 Mb/s rather than 40, a third the size, for a take that's shared from a phone; `"high"` stays the default.

## 1.2.0

Films from code, without the toolbar.

- **`film(element, options)`** films an element and hands the take back, for a page that makes its own films: a scripted take made a frame at a time, silent, with no countdown, in the shape asked, nothing of Closeup's on the page meanwhile but the drawn cursor. Without a script, the element is filmed as it moves on its own for `seconds`; `signal` stops it where it is. Its options are `FilmOptions`, and `Shape` is exported with them.
- **A take without a cursor**: `film`'s `cursor: false` draws none, while a script's moves, clicks and typing still reach the page.

## 1.1.4

- The README's script example is a version 2 script, as one that scrolls must be: written as version 1, its `scroll` step was read as a plain move.
- The README has an API section: `install` and its shortcut (which needs ⌥, ⌘ or Ctrl, or it throws) and what it returns, `open`, `close`, `toggle`, `addAction`, `supportsCapture`, `parseScript`, `loadScript` and `saveScript`, and the types exported with them.

## 1.1.3

- The README's loop is sharper: moving shapes no longer leave pixels behind them.

## 1.1.2

- The README opens on a take Closeup made: the set on its page, filmed from a script, the camera closing in on each click and on the typing.

## 1.1.1

Render keeps every frame, however slowly the machine encodes.

- **Every frame kept.** A rendered take is now encoded as it's made (H.264, through WebCodecs),
  each frame before the next is drawn, so a slow encoder makes the take slower to make, never
  shorter. Before, the recorder could leave out frames its encoder didn't keep up with, without
  saying so: a large take on a machine encoding in software lost about half of them. Where the
  browser can't encode the take at its size, it's recorded as before. A take an odd number of
  pixels wide or tall loses its last column or row, as H.264 needs.
- **A take that fails says why.** If a take can't be made, the page is put back and Closeup says
  what went wrong, instead of staying busy.
- **Videos and sounds keep time.** Render holds videos and sounds playing in the page on the take's
  clock, a step at a time, as it holds animations; before, they played on in real time and raced
  through the take.

## 1.1.0

Scripted takes made a frame at a time, smooth on any machine.

- **Render.** A scripted take can be made a frame at a time instead of recorded as it plays
  (Recording, Render): Closeup holds the page's clock and moves it on a sixtieth of a second for
  each frame, so the motion is even however slowly the machine draws. Silent, and made slower than
  it plays.

## 1.0.0

A camera that closes in on clicks, scrolling while you film, and takes you can trim, speed up and
keep as a GIF.

- **A camera.** Set Zoom in, under Frame, to 1.5× or 2×, and the camera closes in on each click
  inside the frame, the point clicked staying where it is. While close it follows the pointer, as
  a magnifier does, and it draws back once nothing's been clicked or typed for a moment. It
  enlarges the page further rather than the take, so a close-up is as sharp as the rest. Under
  reduced motion it cuts.
- **Scroll while filming.** With the wheel, a trackpad or the keys that scroll: a part of the page
  that scrolls (a list, a code block) scrolls, and otherwise the camera pans down the page. The
  page itself never scrolls, so nothing jumps.
- **Scripts that scroll.** A point can turn the wheel (`"action": "scroll"`, in page pixels), and
  the editor shows the page scrolled as far as the points before it. With the camera on, a
  script's clicks and typing close in, landing as the cursor arrives. The editor keeps every
  change as you make it.
- **Takes by hand.** A countdown before a video (3 seconds unless changed), a timer for a photo,
  and Pause and Resume beside Stop.
- **Keeping a take.** Trim it, play it at 0.5×, 1×, 1.5× or 2×, and keep it as a video or a GIF:
  15 frames a second, up to 800 pixels wide, with only what changed stored in each frame. Your own
  actions get the take as kept.
- **Regular MP4s.** Chrome records a fragmented MP4 with a length of zero, which some players and
  editors trip on. Closeup rewrites it as a regular one when the take stops: the same samples, not
  re-encoded, indexed, with its length.
- **The panel.** Its options in four groups (Frame, Background, Cursor, and Recording or Photo),
  and once something is picked, what the take will film outlined and the rest dimmed.
- **Fixed parts.** A part fixed to the window, picked on a scrolled page, is filmed where the
  stage places it, not where it had been.

### Upgrading from 0.2

Nothing to change: the API is the same. A script that scrolls is version 2 of the format; one
that doesn't is still written as version 1, which 0.x reads, and 0.x's scripts play as they did.
A video by hand now counts down 3 seconds first: set Countdown, under Recording, to Off to start
at once.

## 0.2.0

`open({ pick })` opens Closeup on an element of the page, ready to film, from a button of your
own.

## 0.1.1

No change to the code: the first version published through npm's trusted publishing, with
provenance.

## 0.1.0

The first release: photos and videos of an element or a region, sharp at any size, with a drawn
cursor that follows your mouse or plays a path you draw, on a background, with click sounds.
