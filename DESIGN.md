---
name: The Spotted Ape
description: An independent strategic decision and behavioural design practice, set out like a working decision record.
colors:
  ink: "#0D0B0A"
  paper: "#FFFFFF"
  signal: "#FFFF00"
  surface: "#F3F3F3"
  line: "#D9D9D9"
  muted: "#626262"
  muted-inverse: "#B3B3B3"
  line-inverse: "#555555"
  grey-900: "#202020"
typography:
  display:
    fontFamily: "Inter, 'Inter Fallback', Arial, sans-serif"
    fontSize: "clamp(9.125rem, 4.67rem + 6.96vw, 12.5rem)"
    fontWeight: 600
    lineHeight: 0.92
    letterSpacing: "-0.035em"
    fontFeature: "'ss03', 'cv05'"
  headline:
    fontFamily: "Inter, 'Inter Fallback', Arial, sans-serif"
    fontSize: "clamp(5.25rem, 3.11rem + 3.35vw, 6.875rem)"
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: "-0.03em"
    fontFeature: "'ss03', 'cv05'"
  title:
    fontFamily: "Inter, 'Inter Fallback', Arial, sans-serif"
    fontSize: "clamp(2.5rem, 2.01rem + 0.77vw, 2.875rem)"
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: "-0.03em"
    fontFeature: "'ss03', 'cv05'"
  body-large:
    fontFamily: "Inter, 'Inter Fallback', Arial, sans-serif"
    fontSize: "clamp(1.5rem, 1.34rem + 0.26vw, 1.625rem)"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "-0.019em"
    fontFeature: "'ss03', 'cv05'"
  body:
    fontFamily: "Inter, 'Inter Fallback', Arial, sans-serif"
    fontSize: "clamp(1.125rem, 0.96rem + 0.26vw, 1.25rem)"
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: "-0.014em"
    fontFeature: "'ss03', 'cv05'"
  ui:
    fontFamily: "Inter, 'Inter Fallback', Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: "-0.011em"
    fontFeature: "'ss03', 'cv05'"
  label:
    fontFamily: "Inter, 'Inter Fallback', Arial, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0em"
    fontFeature: "'ss03', 'cv05'"
  label-small:
    fontFamily: "Inter, 'Inter Fallback', Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: "0em"
    fontFeature: "'ss03', 'cv05'"
rounded:
  none: "0"
  field: "4px"
  tile: "8px"
  card: "16px"
  pill: "999px"
spacing:
  grid-gap: "16px"
  gutter: "40px"
  gutter-compact: "20px"
  xs: "clamp(2.75rem, 2.42rem + 0.52vw, 3rem)"
  sm: "clamp(3.4375rem, 2.7rem + 1.16vw, 4rem)"
  md: "clamp(4.1875rem, 3.12rem + 1.68vw, 5rem)"
  lg: "clamp(6.375rem, 4.23rem + 3.35vw, 8rem)"
  xl: "clamp(10.625rem, 6.5rem + 6.44vw, 13.75rem)"
  content-max: "1800px"
components:
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    typography: "{typography.ui}"
    rounded: "{rounded.pill}"
    padding: "16px 28px"
    height: "56px"
  button-primary-hover:
    backgroundColor: "{colors.signal}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
  button-on-ink:
    backgroundColor: "{colors.signal}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "16px 28px"
    height: "56px"
  button-header:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    rounded: "{rounded.pill}"
    padding: "12px 24px"
    height: "44px"
  choice:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.none}"
    padding: "10px 14px"
    height: "44px"
  choice-chosen:
    backgroundColor: "{colors.signal}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
  card-block-ink:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    rounded: "{rounded.card}"
    padding: "32px"
  card-block-surface:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "32px"
  card-kind-tag:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "6px 12px"
  input-field:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.field}"
    padding: "16px"
    height: "56px"
---

# Design System: The Spotted Ape

## Overview

**Creative North Star: "The Decision Record"**

The site is laid out the way the practice works through a decision: the question, the alternatives, the assumptions, the trade-offs, who owns it and when it is reviewed. It doesn't describe the method. It uses it. Each page reads like a working document you would trust with a real decision. The mood is rigorous and calm: black type on white paper, set big and tight, with plenty of space between sections and a strong grid holding it together.

Density follows the page's job. The homepage is sparse: a headline, one supporting statement, then four short sections (provocation, practice, evidence, invitation). Inner pages carry the detail in labelled field-and-value rows, ledgers and cards. Structure comes from space and single rules, never from coloured bands, panels or shadows. Yellow is rare on purpose. It marks only a chosen option, the current page, a focus state or a hovered action. Because it appears so little, it reads as a commitment wherever it does.

The structural reference is hugeinc.com (oversized period-ended headlines, a minimal header with one call to action, a numbered list of services, card strips), used for structure, type and timing only, never its colours, copy, images or code. The previous terracotta, ochre, sand and stone palette, editorial serifs, monospace faces and condensed faces are all rejected. The yellow Spotted Ape logo (`public/logo.png`) is the one brand image and is never redrawn, recoloured, outlined, rotated or cropped.

**Key Characteristics:**
- Black and white across about 85% of each page; yellow only as an accent that marks a commitment.
- One typeface: Inter variable at weight 600 for every heading, set big with tight, size-matched tracking.
- Headlines are short, end in a period and break deliberately.
- Flat: no shadows, no gradients. Depth comes from ink sections and stacked sheets.
- Rounded media and colour blocks (16px), pill buttons, square choice controls.
- Motion stays within 600ms with one standard ease, and all of it turns off under reduced motion.

## Colors

Ink on white with a single high-voltage yellow, plus a quiet grey ramp for hierarchy.

### Primary
- **Ink** (#0D0B0A): A slightly warm near-black. Used for all text, rules, primary buttons, choice borders and the occasional full-bleed section. On ink, text becomes Paper and secondary text becomes Muted Inverse.

### Secondary
- **Signal** (#FFFF00): Accent only. It fills a chosen alternative, draws the current-page bar in the navigation, fills the primary button on hover and focus, draws a card's hover bar and fills the cursor pill. It also fills the button on ink sections, with an ink label.

### Neutral
- **Paper** (#FFFFFF): The main page background (about 85% of every page) and text on ink.
- **Surface** (#F3F3F3): The worksheet grey for instruments and the grey card tone.
- **Line** (#D9D9D9): Row rules in ledgers, the header's bottom edge and section rules.
- **Muted** (#626262): Secondary text on paper. Think of it as pencil: field labels, the grey half of a two-tone card lede, captions.
- **Muted Inverse** (#B3B3B3): Secondary text on ink.
- **Line Inverse** (#555555): Rules on ink, and the 1px edge on ink stacking sheets.
- **Grey 900** (#202020): The raised surface inside ink sections.

### Named Rules
**The Commitment Rule.** Yellow marks a choice, the current place or an action someone is about to take. It is never a section or card background, and never text on white.

**The Semantic Roles Rule.** Components use the role tokens (`--text-primary`, `--text-muted`, `--bg-primary`, `--border-subtle`), never raw hex. `.theme-dark` redefines the roles, so a component switches to ink without new rules.

## Typography

**Display Font:** Inter variable, self-hosted (with a metric-matched Arial fallback, then Arial, then sans-serif)
**Body Font:** Inter variable (same file)
**Label Font:** Inter 500 through `--font-label`; there is no monospace or condensed face.

**Character:** One family doing all the work. Optical sizing (`font-optical-sizing: auto`) gives headlines Inter's Display cut and small text its text cut, from a single file. The look comes from scale contrast and tight tracking, not from pairing fonts. `ss03` (round quotes and commas) and `cv05` (a tailed l) are set once for the whole site. Numbers that line up or change use `tabular-nums`.

### Hierarchy
- **Display** (600, `--display-2xl` / `--display-xl` / `--display-l`, up to 18.75rem, leading 0.92, −0.035em): The homepage hero and the largest statements.
- **Headline** (600, `--heading-1` to `--heading-3`, 3.25–6.875rem, leading 1.05, −0.03em): Page and section headlines. Mobile sizes are set per headline from the compact steps (1.75–3.5rem).
- **Title** (600, `--heading-4` 2.5–2.875rem; card titles 1.75–2.5rem, large cards up to 4.5rem): Sub-sections and card titles, with a maximum width of about 16ch and balanced wrapping.
- **Body Large** (400, 1.5–1.625rem, −0.019em): Supporting statements and the intro line under a page headline.
- **Body** (400, 1.125–1.25rem, leading 1.55, −0.014em): Reading text. Record values are capped at 62ch and card text at 36ch.
- **UI** (500, 16px, −0.011em; 600 on buttons): Navigation, buttons, choice controls and form labels.
- **Label** (500, 14px, untracked, sentence case): Record field labels, ledger column heads, card numbers and kind tags, captions and data. **Label Small** (500, 12px) is only for labels inside the formation diagrams. 12px is the smallest text on the site.

### Named Rules
**The Period Rule.** Headlines are short, end in a period and break where the sense breaks.

**The One Family Rule.** Inter only. No serifs, no monospace, no condensed or narrow faces, no uppercase tracked eyebrows. Labels are sentence case at weight 500.

## Layout

The page uses a 4, 8 and 12 column grid inside a 1800px maximum width. Gutters are 40px, dropping to 20px below 768px, and the grid gap is 16px (8px for tight groups). Breakpoints are 375, 767/768, 1023/1024, 1199 and 1800px.

Section spacing follows a fluid five-step scale: xs 44–48px, sm 55–64px, md 67–80px, lg 102–128px and xl 170–220px. Sections are separated by space or a single 1px rule, never by background bands. The header is sticky at 80px.

The first viewport of every page has something to read or use straight away. Anything whose only job is to point at the next thing is removed. Card rows are three columns on desktop and become a swipeable, snapping row below 1024px; longer strips scroll horizontally at every width with step buttons. A record row is a label column (about 2 parts) beside a value column (about 10 parts), and stacks on small screens.

**The Space Over Panels Rule.** Structure comes from whitespace and single rules. If a section seems to need a box around it, give it more space instead.

## Elevation & Depth

The system is flat. Surfaces sit flat at rest and nothing casts a shadow, with one exception: the formation instrument on the About page is raised (`--shadow-instrument`, `0 24px 64px rgba(0,0,0,0.55)`) because it is shown as a physical object on ink. Depth otherwise comes from the ink/paper contrast and from the stacking sheets, where a covered card scales to 0.95 and its content dims as the next sheet slides over it.

**The Flat-By-Default Rule.** No shadows and no gradients on cards, buttons, panels or the header. The current-page marker is a 3px yellow bar, not a lift.

## Shapes

There are three corner treatments, and each tells you what kind of thing you are looking at. Card colour blocks and image frames are softly rounded (`--radius-card`, 16px), and small tiles are 8px. Buttons, the menu trigger, kind tags and the cursor pill are full pills. Choice controls, record rows, ledgers and panels stay square, so the control you use to commit is never mistaken for a card or a button. Form fields have a barely-there 4px corner.

Borders are 1px ink and used sparingly: choice controls, outlined media frames and the kind tag. A record opens with a single ink rule and has no closing rule.

**The Square Commitment Rule.** Choice controls keep square corners and a 1px ink border. Rounding one would make it look like a card or a button.

## Components

The feel throughout is confident and exact: solid pills, oversized card titles and square commitment controls.

### Buttons
- **Shape:** Full pill (999px).
- **Primary:** An ink pill with a white label, at least 56px tall, padding 16px 28px, Inter 600 16px. There is one primary per view.
- **Hover / Focus:** A yellow circle grows from the pointer (or from the centre on keyboard focus) to fill the pill over 700ms, and the label turns ink. This is the one animation allowed past 600ms. A trailing SVG arrow nudges 2px up and right.
- **On ink:** The same pill in yellow with an ink label; its hover fill is white.
- **Header "Let's talk":** The same pill at 44px, padding 12px 24px, 14px label.
- **Secondary:** A text link with a 1px underline and the SVG arrow, at least 48px tall. Its letters roll up one line on hover and focus (600ms, staggered 10ms per letter), and the arrow nudges 3px. No Unicode arrows anywhere.

### Chips
- **Kind tag:** A paper pill with a 1px ink border, padding 6px 12px, in the Label style. It sits over the top-left corner of a media card's frame.

### Cards / Containers
- **Corner Style:** 16px on colour blocks and media frames. Text under media stays unboxed.
- **Block cards:** An ink, surface or paper colour block with 32px padding and a minimum height of 380–520px. The number, title and labelled fields are separated by 1px rules in the card's own line colour.
- **Media cards:** A 4:5 rounded frame built from the item's own content (a quote, a research question, a map), with a two-tone lede below: the title in full colour, its line continuing in grey at the same size.
- **Shadow Strategy:** None (see Elevation & Depth).
- **States:** One stretched title link per card. On hover and focus, the title underline draws in, a 6px yellow bar draws along the foot (or the top of the media), the arrow nudges and media zooms to 1.05 over 500ms. Focus adds a 3px ink outline offset by 4px. Cards never fill yellow.
- **Cursor pill:** An ink pill (44px, Inter 600 14px) that scales in at the pointer and fills yellow from the centre. Its labels are "Read." or "Explore.". It only appears with a fine pointer, and keyboard focus shows it in the card's top-right corner.

### Inputs / Fields
- **Style:** A white field, 56px minimum height, 16px padding, 4px corner, with a transparent 1px border. Labels are UI 500, with optional hints in Muted 400.
- **Focus:** A 2px ink outline offset by 2px.
- **Error:** The border turns ink on `:user-invalid`. Textareas start at 160px and resize vertically.

### Navigation
- **Desktop:** The wordmark on the left ("THE SPOTTED APE", Inter 600 15px, +0.06em, 10px from a 30px ape mark), links on the right at UI 500 16px, and one "Let's talk" pill. On hover, a 1px ink underline draws in from the left. The current page gets a 3px yellow bar. The header is white with a 1px Line rule along its bottom.
- **Mobile (below 1024px):** The "Let's talk" pill stays in the header, beside an outlined menu pill of the same size (44px, Inter 600 14px). Below 768px the menu pill shows its icon alone and keeps "Menu" as its accessible name; below 375px the ape shows without the wordmark, in the header and in the open menu. The menu opens a full-screen white dialog whose Close pill takes the menu pill's place at the same size. The panel fades in (400ms), the links rise one after another (500ms, 60ms apart), and closing fades out (300ms).

### Decision Record (signature)
- The site's one instrument: a single ink opening rule, then field-and-value rows separated only by space. No panel fill, no row rules, no closing rule. Field labels are in the Label style in Muted, and values are Body text up to 62ch. Choice controls inside it keep their 1px ink border, and the chosen one fills yellow.

### Ledger
- Dense reference lists such as schedules, resources and comparisons: a 1px ink opening rule, Line rules between rows, column heads in the Label style, and rows that stack below 768px. Where a row has real content to show, an optional 4:5 ink preview (240px, 16px corners) follows the pointer.

## Do's and Don'ts

### Do:
- **Do** keep Paper as about 85% of each page, with Ink for text and occasional full-bleed sections.
- **Do** use Inter 600 for every heading, with the tracking token that matches its size (−0.035em display, −0.03em heading).
- **Do** end headlines with a period and break them deliberately.
- **Do** use the 16px card radius for colour blocks and image frames, pills for buttons and tags, and square corners for choice controls.
- **Do** keep new animations within 600ms on `cubic-bezier(0, 0, .2, 1)`, give every hover effect a keyboard-focus equivalent, and turn all motion off under `prefers-reduced-motion`.
- **Do** mark duplicate or decorative text (rolled letters, cursor pills, media type that repeats a title) as `aria-hidden`.
- **Do** self-host every font from `public/fonts/`.

### Don't:
- **Don't** use yellow as a section or card background, or as text on white.
- **Don't** use the retired terracotta, ochre, sand, stone or warm off-white palette.
- **Don't** introduce serif, monospace, condensed or narrow faces, or uppercase tracked labels.
- **Don't** add shadows or gradients outside the About formation instrument.
- **Don't** separate sections with background bands; use space or a single rule.
- **Don't** use Unicode arrows in links or buttons; use the SVG `Arrow` component.
- **Don't** redraw, recolour, outline, rotate or crop the yellow ape logo.
- **Don't** reuse Huge's colours, copy, images or code; borrow only its structure, type and timing.
