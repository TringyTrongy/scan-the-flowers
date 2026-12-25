---
name: Scan the Flowers
description: A flower carpet on a red oxide floor that is also a QR code.
colors:
  floor: "#7b2118"
  floor-lit: "#8d2a1f"
  floor-shade: "#64180f"
  deep: "#4d110b"
  flour: "#f7f3ec"
  gold: "#f7c948"
  crimson: "#a30f2d"
  terracotta: "#b5644f"
typography:
  display:
    fontFamily: "Ranga, cursive"
    fontSize: "clamp(4rem, 7.2vw, 6.6rem)"
    fontWeight: 700
    lineHeight: 0.82
  headline:
    fontFamily: "Ranga, cursive"
    fontSize: "2.3rem"
    fontWeight: 700
    lineHeight: 1
  verdict:
    fontFamily: "Mukta, Noto Sans, sans-serif"
    fontSize: "1.375rem"
    fontWeight: 600
    lineHeight: 1.25
  lead:
    fontFamily: "Mukta, Noto Sans, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 400
    lineHeight: 1.4
  body:
    fontFamily: "Mukta, Noto Sans, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Mukta, Noto Sans, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 600
  small:
    fontFamily: "Mukta, Noto Sans, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
rounded:
  control: "0.5rem"
  swatch: "1rem"
components:
  button-primary:
    backgroundColor: "{colors.flour}"
    textColor: "{colors.deep}"
    typography: "{typography.label}"
    rounded: "{rounded.control}"
    height: "2.9rem"
    padding: "0 1.2rem"
  button-primary-hover:
    backgroundColor: "{colors.gold}"
  button-secondary:
    textColor: "{colors.flour}"
    typography: "{typography.label}"
    rounded: "{rounded.control}"
    height: "2.9rem"
    padding: "0 1.2rem"
  button-secondary-hover:
    backgroundColor: "{colors.deep}"
  input:
    backgroundColor: "{colors.deep}"
    textColor: "{colors.flour}"
    rounded: "{rounded.control}"
    height: "3rem"
    padding: "0 0.9rem"
---

# Design System: Scan the Flowers

## Overview

**Creative North Star: "A pookalam on a red oxide floor"**

The carpet is the page. It is drawn large and round on a warm red floor, and the words and controls stand beside it. Rice flour, marigold gold and crimson carry everything else. The voice is first person, plain and playful.

The carpet is really a QR code, and the page proves it: after every sweep it decodes its own picture and reports what it read.

**Key Characteristics:**
- One large object, a short column of controls beside it.
- Warm, flat surfaces. Painted texture lives in the carpet, not in the interface.
- A display face with a hand-drawn feel over a calm, readable sans.
- Claims come from a real scan.

## Colors

A warm, low-count interface palette, so the flowers can be as loud as they like.

### Primary
- **Red Oxide Floor** (`floor`): the page ground and browser theme colour, and the flat ground of the saved picture. On screen the first view lays a soft radial pool over it, from `floor-lit` through `floor` to `floor-shade`, centred behind the carpet.
- **Rice Flour** (`flour`): text on the floor, the carpet's light squares, the filled button, and the whole background of the explanation section.

### Secondary
- **Marigold Gold** (`gold`): the title, a failed scan message, the primary button's hover and the focus ring on the floor.
- **Crimson** (`crimson`): headings and link hover on flour.

### Neutral
- **Deep Oxide** (`deep`): text on flour, the input well, the carpet's bed, secondary button hover and the focus ring on flour.
- **Terracotta Line** (`terracotta`): the rules above and below the verdict and the input's inner stroke.

### Flower sets

Flower colours belong to the carpet. Changing the set repaints the flowers only; the page keeps its own palette.

| Set | Data squares, centre outward | Corner squares | Border and leaf fans |
|---|---|---|---|
| Onam | `#c4122f` `#d9480f` `#8f1457` `#c4122f` `#5b2a86` | `#a30f2d` | `#f2a900` `#d9480f` `#8f1457` `#f7c948` |
| Roses | `#b3123a` `#c21f5b` `#7d1038` `#b3123a` `#a3195b` | `#7d1038` | `#ef7d9d` `#b3123a` `#f6c3cf` `#7d1038` |
| Leaves | `#1f6b3a` `#2f7d32` `#14523a` `#3b6e1f` `#1f6b3a` | `#14523a` | `#9bc53d` `#1f6b3a` `#f2a900` `#14523a` |
| Night | `#2b2a72` `#5b2a86` `#1d3f8f` `#3a1f6b` `#2b2a72` | `#231a5c` | `#8fa3e8` `#2b2a72` `#f7c948` `#5b2a86` |

### Named Rules
**The Dark Flower Rule.** Squares a scanner reads as dark stay dark: data flowers use deep, saturated colours over a bed darkened from the same hue, and light squares stay flour. Pale and bright colours go in the border and leaf fans, outside the code.

## Typography

**Display Font:** Ranga 700 (fallback cursive)
**Body Font:** Mukta Vaani 400 and 600 (fallback Noto Sans, sans-serif)

Both are self-hosted Latin subsets with `font-display: swap`. The CSS family name for Mukta Vaani is `Mukta`.

**Character:** Ranga gives the headings a painted, festive line. Mukta Vaani stays quiet and legible around it.

### Hierarchy
- **Display**: the page title only, set tight and in gold.
- **Headline**: section headings on flour, in crimson. Headings balance their line breaks.
- **Verdict**: the scan result, the most important sentence on the page.
- **Lead**: the one-line explanation under the title.
- **Body**: running text and the flower count.
- **Label**: buttons, field label and legend.
- **Small**: footer notes and flower set names.

### Named Rules
**The Two Voices Rule.** Ranga is for headings. Everything a person reads at length or operates is Mukta Vaani.

## Layout

The first view fills the screen height and centres two columns: the carpet, then a column 19rem to 27rem wide. The carpet is square, sized to the smaller of the screen height less 2rem and 58% of the width. Gaps and side padding scale with the viewport.

The explanation section below is three equal columns with generous padding, and a two-column footer spanning all three.

At 860px and below everything is one column. The order becomes title, lead, carpet, verdict, then controls. The carpet takes the full width up to 34rem, the title is fixed at 4rem, and the explanation and footer stack.

Spacing is set by eye in small rem steps, mostly 0.6rem to 1.2rem within the control column. There is no formal spacing scale.

## Elevation & Depth

The interface is flat. Depth comes from tone: a lit floor, a darker input well, and the flour section as a solid change of ground.

The carpet is the one object that casts a shadow. It is painted on the canvas under the flour disc (`rgba(20,4,2,.6)`, blur of one square, offset down 0.35 of a square), so the carpet reads as lying on the floor.

### Named Rules
**The One Shadow Rule.** Only the carpet casts a shadow. Buttons, the input and sections have none.

## Shapes

Round things are the world: the flour disc, the concentric flower rings, petals, and the petals that fly off when swept. The code inside stays a square grid.

Controls are gently rounded (`control`), with 2px flour outlines on buttons. Flower set swatches are a four-segment capsule with rounded outer ends, ringed in flour when chosen. Sections are square-edged and full width.

## Components

### Buttons
- **Shape:** gently rounded, 2px flour border, semibold label, at least 2.9rem tall.
- **Primary:** flour fill with deep text. One per view: the sweep action.
- **Secondary:** outline only, flour text.
- **Hover / Focus:** hover applies only on devices that hover; primary turns gold, secondary fills deep. Focus is a 3px gold ring, offset 3px.
- **Disabled:** 60% opacity and the default cursor.

### Inputs / Fields
- **Style:** full-width deep well with no border and a 1.5px terracotta inner stroke, under a semibold label.
- **Focus:** the gold ring.
- **Errors:** reported in the verdict in gold, not on the field.

### Flower set picker
A row of radio choices: a capsule of four colours from the set with its name below. Selected shows a flour ring plus a semibold, underlined name, so colour is not the only cue. Each choice is at least 2.75rem tall.

### Verdict
The result of the last scan, between two terracotta rules, with the flower count beneath. It holds a minimum height so the controls do not jump. A failed scan turns the sentence gold. Screen readers get the sentence after a short pause.

### Carpet
The signature component, painted on a canvas. A flour disc speckled with two lighter and darker flours, four rings of marigolds round the edge, leaf fans between the code and the border where they fit, and one ruffled marigold on each dark square with a slight jitter. Each bloom is darkest in the middle. The three big corner squares use one solid colour per set. Dragging sweeps flowers away.

**Motion:** the carpet lays itself from the centre outward in about 1.3 seconds, and swept flowers scatter petals that fade within a second. With reduced motion, both are skipped and the carpet appears finished.

## Do's and Don'ts

### Do:
- **Do** let the carpet lead, with words and controls beside it.
- **Do** scan the carpet before saying it works, and say plainly when it does not.
- **Do** switch the focus ring to deep on flour ground.
- **Do** write in the first person, in short plain sentences.
- **Do** check any new flower set with the decoder before offering it.

### Don't:
- **Don't** put decoration over the code or lighten its dark flowers.
- **Don't** add shadows or gradients to controls.
- **Don't** let a flower set recolour the page.
- **Don't** present this as how a real pookalam is made.
