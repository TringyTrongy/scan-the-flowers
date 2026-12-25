# Scan the Flowers

This is a QR code. It’s also a flower carpet, after the Onam pookalam.

**[Point your phone at it](https://tringytrongy.github.io/scan-the-flowers/)**

![A hand clears flowers from a round carpet that is also a QR code, until it stops scanning.](media/scan-the-flowers.gif)

- Type a link and it becomes flowers.
- Sweep some away. The page scans the carpet again each time and tells you whether it still reads.
- Pick other flowers, and save the picture.

## What I found

I took flowers away in steps of five from the page's own link until it stopped scanning. Five tries each, 688 flowers outside the fixed parts.

| | Flowers it could lose |
|---|---|
| Scattered at random | 35 to 55 |
| One patch, growing outwards | 155 to 180 |

The code works in groups of eight squares. One missing flower can spoil its whole group, so scattered holes spoil more groups than one patch does.

## How it works

- `src/qr.js` turns text into a QR code, sizes 1 to 10. It uses the strongest repair level when the text is short enough. The tests read every size and level back with a separate decoder.
- `src/carpet.js` paints it. Dark squares are flowers on a darker bed. Light squares are rice flour.
- The page checks itself with [jsQR](https://github.com/cozmo/jsQR), on a 460-pixel picture of the carpet, and then on a 610-pixel one if that fails.

Plain HTML, CSS and JavaScript, with no build step. `npm start` serves it and `npm test` runs the tests.

## Limits

- No print, no real phone and no real flowers have been tried. I tried 48 pictures of the page's own link, in all four flower sets, at six sizes, sharp and blurred. ZXing read all 48 and OpenCV read only 18, so some scanners will be fussier than others.
- Up to 213 letters in plain English. Other scripts and emoji take more room, and an old scanner may show them wrongly, because the code doesn't say which alphabet it uses.
- The colours are chosen so the flowers stay dark enough. A real pookalam is freer than this.

Read: [QR code](https://en.wikipedia.org/wiki/QR_code) and [Onam](https://en.wikipedia.org/wiki/Onam) on Wikipedia.

Built with Claude Code. Fonts: Ranga and Mukta Vaani, both under the Open Font License. jsQR is under Apache 2.0. Code: MIT.
