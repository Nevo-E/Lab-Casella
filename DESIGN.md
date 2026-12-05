---
name: Laboratorio Casella
description: Technical airsoft workshop in Vigonza (PD), drawn as a workshop technical plate.
colors:
  paper: "#fbfbf8"
  paper-2: "#f1f3f1"
  ink: "#13171a"
  ink-2: "#434c53"
  blueprint-blue: "#2b5d86"
  blueprint-blue-deep: "#1f4767"
  rule: "#c9d3da"
  rule-2: "#9fb0bc"
  blue-wash: "rgba(43,93,134,.09)"
  white: "#ffffff"
  error-red: "#a3322a"
  success-green: "#1d6b3c"
typography:
  display:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(2.6rem,4.1vw,4rem)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(2.1rem,3.6vw,3.25rem)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.01em"
  spec-figure:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(1.9rem,3vw,2.6rem)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.01em"
  phone:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(2.2rem,4.4vw,3.6rem)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "1.45rem"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.01em"
  part-name:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "1.35rem"
    fontWeight: 700
    lineHeight: 1.25
  body:
    fontFamily: "Barlow, system-ui, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.6
    fontFeature: "tnum"
  lead:
    fontFamily: "Barlow, system-ui, sans-serif"
    fontSize: "1.15rem"
    fontWeight: 400
    lineHeight: 1.6
  button:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "1.05rem"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.06em"
  nav:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "0.08em"
  label:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "0.78rem"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "0.09em"
rounded:
  hairline: "2px"
  circle: "50%"
spacing:
  inset: "6px"
  sm: "12px"
  md: "20px"
  lg: "28px"
  xl: "48px"
  gutter: "clamp(18px,4vw,48px)"
  section: "clamp(72px,9vw,120px)"
  sheet-max: "1240px"
components:
  button-primary:
    backgroundColor: "{colors.blueprint-blue}"
    textColor: "{colors.white}"
    typography: "{typography.button}"
    rounded: "{rounded.hairline}"
    padding: "0 20px"
    height: "48px"
  button-primary-hover:
    backgroundColor: "{colors.blueprint-blue-deep}"
    textColor: "{colors.white}"
  button-line:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.hairline}"
    padding: "0 20px"
    height: "48px"
  button-line-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
  nav-link:
    textColor: "{colors.ink-2}"
    typography: "{typography.nav}"
    padding: "6px 0"
  nav-link-hover:
    textColor: "{colors.ink}"
  title-block-cell:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.spec-figure}"
    padding: "16px 20px 18px"
  part-number:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.blueprint-blue}"
    rounded: "{rounded.circle}"
    size: "34px"
  bom-row-hover:
    backgroundColor: "{colors.blue-wash}"
  platform-code:
    textColor: "{colors.blueprint-blue}"
    rounded: "{rounded.hairline}"
    padding: "6px 7px 5px"
  material-tag:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.hairline}"
    padding: "5px 10px 4px"
  input-field:
    backgroundColor: "{colors.white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.hairline}"
    padding: "12px 13px"
  contact-call-panel:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    padding: "clamp(28px,4vw,52px)"
  contact-write-panel:
    backgroundColor: "{colors.paper-2}"
    textColor: "{colors.ink}"
    padding: "clamp(28px,4vw,52px)"
  callbar-call:
    backgroundColor: "{colors.blueprint-blue}"
    textColor: "{colors.white}"
    typography: "{typography.button}"
    height: "60px"
  callbar-whatsapp:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    height: "60px"
---

# Design System: Laboratorio Casella

## Overview

**Creative North Star: "The Workshop Plate"**

The site is a sheet from a service manual. A warm drafting-paper ground carries ink line art and condensed technical lettering; one blueprint blue marks every callout, leader line and action. Content is organised the way a technical drawing is: a framed plate with a zone strip, a title block of spec values, a parts list with circled position numbers, and dimension lines that separate one section from the next.

Density is moderate and ruled. Columns are divided by hairlines rather than gaps, so the page reads as one continuous drawing sheet instead of floating cards. Everything is flat: depth comes from line weight (1.5px ink frames over 1px grey hairlines), never from shadow. Motion is a single idea: the exploded view assembles itself apart once on load, and only when the visitor has not asked for reduced motion.

The world refuses the category's dark tactical hero photo and card grid. The one photograph on the page is framed like a figure on the plate, captioned "Fig. 2", and lightly desaturated.

**Key Characteristics:**
- Drafting paper ground, ink line work, one blueprint blue accent.
- Barlow Condensed for every label, heading, number and action; Barlow for running text; tabular figures throughout.
- Frames and hairline cell dividers instead of cards; 2px corners at most on rectangles.
- Circled part numbers, title-block cells, dimension-line dividers and an exploded-view SVG as the signature devices.
- Calling the technician is always one tap away; on phones a fixed bar holds Call and WhatsApp.

## Colors

A near-monochrome drafting palette: paper, two inks, two rule greys, and one blueprint blue that carries all emphasis.

### Primary
- **Blueprint Blue** (`blueprint-blue`): the single accent. Primary buttons, callout circles and leader lines in the drawing, circled part numbers, platform codes, step counters, level bars, links, focus outline, text selection, the centre axis of the drawing.
- **Deep Blueprint** (`blueprint-blue-deep`): hover state of the primary button. Nowhere else.
- **Blue Wash** (`blue-wash`): the translucent blue fill inside drawn parts and the hover tint on parts-list rows. The drawing panel's construction grid uses the same blue at 6% alpha.

### Neutral
- **Drafting Paper** (`paper`): page ground, plate, title block, nav (at 94% opacity), contact call panel, mobile call bar.
- **Tracing Grey** (`paper-2`): the one tonal step: the write-to-us form panel, map placeholder, scrollbar track.
- **Ink** (`ink`): headings, body text, all line art, 1.5px frames, the outline button and its hover fill.
- **Pencil** (`ink-2`): secondary text, cell labels, captions, table headers, dimension text.
- **Hairline** (`rule`): 1px cell dividers, inner plate border, section separators.
- **Guide Grey** (`rule-2`): stronger rules: table header underline, input borders, material tags, dashed guide lines in the drawing, scrollbar thumb.
- **White** (`white`): text on blue, and the input field fill so fields sit slightly brighter than paper.

### Semantic
- **Error Red** (`error-red`) and **Success Green** (`success-green`): form status messages and the invalid-field border only.

### Named Rules
**The One Blue Rule.** Blueprint Blue is the only chromatic color in the interface. If something needs emphasis, it is blue, ink-weighted, or larger; never a second hue. Red and green exist only to report form state.

**The Ink-Means-Structure Rule.** Ink is for frames that hold content (plate, title block top rule, contact block, bench figure, footer top rule) at 1.5px; grey hairlines at 1px divide cells inside them. Swapping the two breaks the drawing's hierarchy.

## Typography

**Display Font:** Barlow Condensed (with Arial Narrow, sans-serif), self-hosted woff2, weights 400 and 700.
**Body Font:** Barlow (with system-ui, sans-serif), self-hosted woff2, weights 400 and 700.

**Character:** Condensed grotesque lettering like the stencilled labels on a technical drawing, paired with a plain, open sans for reading. The condensed face does all the talking in capitals; the body face never goes uppercase.

### Hierarchy
- **Display** (700, clamp 2.6–4rem, line-height 1, uppercase): the page H1 only.
- **Headline** (700, clamp 2.1–3.25rem, line-height 1, uppercase): section H2s.
- **Spec figure** (700, clamp 1.9–2.6rem, line-height 1): the value inside a title-block cell. The phone number in the contact block uses the same treatment one size up (clamp 2.2–3.6rem).
- **Title** (700, 1.45rem, line-height 1, sentence case): H3s in steps, platform and level columns. The form panel heading is the one uppercase H3 (1.6rem).
- **Part name** (700, 1.35rem, line-height 1.25): the name column of the parts list.
- **Body** (400, 1.0625rem, line-height 1.6, tabular figures; 1rem under 640px): running text, kept to 34–36rem in lead and section-intro paragraphs.
- **Lead** (400, 1.15rem, Pencil): the one sentence under the H1.
- **Button** (700, 1.05rem, 0.06em tracking, uppercase): buttons and the mobile call bar.
- **Nav** (400, 1rem, 0.08em tracking, uppercase): header links.
- **Label** (400, 0.78rem, 0.09em tracking, uppercase, Pencil): title-block cell labels, figure captions, table headers, form labels (0.8rem), definition terms. Drawing labels in the SVG use the same face at 15px with 0.06em tracking.

### Named Rules
**The Condensed-Caps Rule.** Uppercase belongs to Barlow Condensed with positive tracking (0.04–0.12em). Body copy is never set in capitals.

**The Tabular Rule.** Figures are always tabular (`font-variant-numeric: tabular-nums` on body), so part numbers and spec values align like a drawing's schedule.

## Layout

One centred sheet: `min(100% - 2 × gutter, 1240px)`, with a fluid gutter of 18–48px. Sections open with a fluid top padding (72–120px) and no bottom padding; the next section's dimension-line header does the separating.

Inside the sheet, layout is ruled grid rather than gapped grid: multi-column blocks (hero split 0.9fr/1.1fr, title block 4 columns, platforms 4, levels 3, speedsoft 2, contact 2, bench 1.25fr/0.75fr) sit edge to edge with 1px hairlines between cells. The first column of a ruled row drops its left padding so text aligns to the sheet edge.

Recurring spacing literals: 6px (inner frame inset, label-to-field gap), 12px (button group gap), 20px (cell and button horizontal padding), 28px (column padding), 48px (block offsets). The only spacing custom properties in the build are the gutter and the sheet width.

**Responsive.** Two breakpoints.
- At 980px and below: the nav links hide (logo and Call button remain), every two-column block stacks, the title block and platforms go to 2 columns, levels go to 1; vertical hairlines become horizontal ones.
- At 640px and below: the nav Call button hides, the zone strip hides, hero actions go full width, the hero address hides, platforms go to 1 column, form rows stack, the parts list drops its header and becomes a two-column grid (circled number spanning two rows), the drawing's labels and callouts enlarge (25px labels, 21px circles) and dimension text hides, and the fixed call bar appears with 68px of body padding reserved for it.

Anchor scrolling is smooth with an 84px scroll padding to clear the sticky nav.

## Elevation & Depth

Completely flat. There are no drop shadows anywhere. Depth is expressed by line hierarchy: 1.5px ink frames contain, 1px hairlines divide, and some frames carry a second inner rule inset by 6–7px (the plate's `::before` border, and a 1px Hairline outline inset 7px on the bench caption, contact block and map) to read as a drawing border. The only `box-shadow` in the system is the input focus ring.

### Shadow Vocabulary
- **Focus ring** (`box-shadow: 0 0 0 3px rgba(43,93,134,.16)`): text inputs and textareas on focus, together with a Blueprint Blue border. Not a surface shadow.

### Named Rules
**The Double-Rule Rule.** A frame that holds a major block may get an inner hairline inset (6–7px) to read as a drawing border. Nothing gets a shadow to lift it.

## Shapes

Rectangles are square-cornered or nearly so: 2px radius on buttons, inputs, material tags and platform codes; 0 on frames, cells, the plate and the contact block. Circles are reserved for drafting devices: part numbers, step counters, and callout tags in the drawing. Rule ends are drawn, not implied: the section divider terminates in two filled arrowheads between short vertical extension lines.

### Named Rules
**The Hairline Corner Rule.** No rectangle in the interface exceeds a 2px radius. Roundness means "this is a numbered callout", and only circles carry that meaning.

## Components

### Buttons
Square, condensed, uppercase, and plain: like the labelled switches on a bench instrument.
- **Shape:** 2px radius, 1.5px border, minimum height 48px (42px in the nav), 20px horizontal padding (16px in the nav), 10px gap to an 18px stroke icon.
- **Primary:** Blueprint Blue fill and border, white text. Used for Call and form submit.
- **Hover:** fill and border move to Deep Blueprint over 0.25s on the house ease.
- **Line (secondary):** transparent with an Ink border and Ink text; on hover it inverts to an Ink fill with Paper text. Used for WhatsApp and secondary routes.
- **Disabled:** 55% opacity with a progress cursor (form submit while sending).
- **Focus:** the global 2px Blueprint Blue outline at 3px offset.

### Navigation
Sticky header, 72px tall, Paper at 94% opacity with a Hairline bottom rule. Logo left (40px tall; 34px on phones), condensed uppercase links in Pencil, primary Call button right. Link hover: text goes to Ink and a 1.5px Blueprint Blue underline appears. Links hide at 980px; the Call button hides at 640px, where the call bar takes over.

### Plate (hero frame)
The hero is a framed drawing sheet: 1.5px Ink border with an inner Hairline border inset 6px, a zone strip of six lettered cells (A–F, 0.72rem condensed, 0.12em tracking) across the top, the copy column and the drawing column split by a hairline, and the title block closing the bottom.

### Title Block (spec strip)
Four equal cells under a 1.5px Ink top rule, divided by hairlines. Each cell stacks a Label, a Spec figure, and a short Pencil note at 0.92rem. A full-width note row below (0.82rem, Pencil) carries the asterisk qualification for declared values. Goes to 2×2 at 980px.

### Parts List (BOM table)
Services are presented as a bill of materials. Column headers are Labels over a Guide Grey rule; rows are divided by Hairlines with 20px vertical padding. Column one holds a circled part number, column two the part name in condensed 700, column three the description in Pencil. Rows tint with Blue Wash on hover. Under 640px the header hides and each row becomes a two-column grid.

### Part Number
A 34px circle with a 1.4px Blueprint Blue stroke, Paper fill, and the number in condensed 700 Blueprint Blue, always two digits (01, 02…). It appears in the parts list and in the drawing legend, and matches the callout tags in the drawing so the legend reads as the drawing's key. Step counters in the process list use the same device at 40px with an automatic counter.

### Section Divider (dimension line)
Every section header is a two-column row (H2 left, Pencil intro right, bottom-aligned) closed by a dimension line: a 1.2px Ink line spanning the full sheet width, 1.5px Ink extension lines at both ends, and filled Ink arrowheads pointing outward, drawn as a 14px-tall pseudo-element. It replaces any decorative rule or spacer.

### Exploded View (SVG drawing)
The signature illustration. Conventions, all defined as classes on the drawing:
- **Part outlines:** 1.6px Ink, round joins and caps; secondary detail lines 1px Ink.
- **Fills:** Blue Wash for solid parts; a 45° 6px Ink hatch pattern for sectioned material.
- **Axes:** 0.9px Blueprint Blue centre lines with a long-dash/dot pattern (14 3 2 3).
- **Guides:** 0.9px Guide Grey dashed (3 4) construction lines.
- **Gear teeth:** 7px Ink strokes broken into dashes.
- **Callouts:** 1.1px Blueprint Blue leader lines ending in 14px-radius circular tags (Paper fill, Blueprint Blue stroke, condensed 700 numbers), with uppercase condensed labels beyond them.
- **Dimensions:** thin lines with arrowhead markers and 12.5px condensed Pencil text; hidden on phones.
- **Ground:** the drawing panel carries a 24px construction grid in Blueprint Blue at 6% alpha.
- **Motion:** each part group starts offset along the axis (±22 to ±60px horizontally, −12 to −24px vertically for gears) and settles in over 1.4s on the house ease, only under `prefers-reduced-motion: no-preference`.
- A caption row below the drawing pairs two Labels ("Tav. 1 …" left, qualifier right).

### Columns (platforms, levels, steps)
Ruled columns rather than cards. Platforms: four columns, each heading paired with a three-letter code in a 1.4px Blueprint Blue box (2px radius), and a list whose items are marked by a 10px Blueprint Blue dash, under a dashed Guide Grey rule. Levels: three columns, each led by a level bar of three 22×6px cells outlined in Blueprint Blue, filled to indicate level. Steps: a numbered list with circled counters and hairline separators.

### Material Tags
Small condensed uppercase tags: 1px Guide Grey border, 2px radius, Paper fill, 0.95rem with 0.06em tracking. Static, not interactive.

### Contact Block
A two-panel frame (1.5px Ink border, inner Hairline outline inset 7px). Left panel on Paper: H2, a Pencil intro, the phone number set as a Spec figure (turns Blueprint Blue on hover), primary and line buttons, and a definition list of email and address with Label terms. Right panel on Tracing Grey: the form. The map sits beneath, framed in Ink with no top border, slightly greyscaled (55%). Stacks at 980px.

### Inputs / Fields
- **Style:** white fill, 1px Guide Grey border, 2px radius, 12px × 13px padding, body font at 1rem, Blueprint Blue caret. Labels above in condensed uppercase Pencil (0.8rem).
- **Focus:** border goes Blueprint Blue with the 3px focus ring; no outline.
- **Error:** after interaction, invalid fields take an Error Red border; the status line below the form reports in Error Red or Success Green.
- **Consent:** a 17px checkbox tinted Blueprint Blue, label at 0.92rem Pencil.

### Mobile Call Bar
Below 640px a fixed bottom bar spans the viewport: two equal 60px cells under a 1.5px Ink top rule. Left cell Call on Blueprint Blue with white text; right cell WhatsApp on Paper with Ink text. Button typography, 18px icons. The body reserves 68px of bottom padding for it.

### Footer
A 1.5px Ink top rule, 0.88rem Pencil text, legal line and address with a Blueprint Blue privacy link, wrapping on narrow screens.

## Do's and Don'ts

### Do:
- **Do** use Blueprint Blue for every action, link, callout and part number, and for nothing decorative.
- **Do** separate columns with 1px Hairline rules and contain blocks with 1.5px Ink frames.
- **Do** open every section with the dimension-line header (H2 left, intro right).
- **Do** number listed items with the circled part-number device, two digits, matching the drawing's callouts.
- **Do** set every label, heading, number and button in Barlow Condensed, uppercase labels tracked 0.04–0.12em.
- **Do** keep a Call and a WhatsApp action within one tap on every viewport; on phones the fixed call bar carries them.
- **Do** gate drawing motion behind `prefers-reduced-motion: no-preference`.
- **Do** qualify declared performance figures with an asterisk note in the title block.

### Don't:
- **Don't** add drop shadows or elevation; the only box-shadow is the input focus ring.
- **Don't** round a rectangle beyond 2px or build rounded cards; circles are reserved for numbered callouts.
- **Don't** introduce a second accent hue; red and green are for form state only.
- **Don't** set body copy in uppercase or in the condensed face.
- **Don't** use a dark tactical hero photograph or a card grid; photography appears framed and captioned as a figure.
