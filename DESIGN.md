---
name: Mastervice Autoshop
description: A light, trustworthy service-centre front desk for a two-branch Quezon auto repair shop, built from the shop's logo colours.
colors:
  action-red: "#c90513"
  action-red-bright: "#dc1420"
  swoosh-navy: "#0b1f3f"
  navy-raised: "#12294f"
  navy-deep: "#081731"
  workshop-blue: "#2a5a92"
  workshop-blue-on-navy: "#8fb4e3"
  open-green: "#17864a"
  open-green-on-navy: "#34c46f"
  service-paper: "#f7f8fa"
  band-grey: "#edf1f5"
  card-white: "#ffffff"
  well-grey: "#f2f5f8"
  skeleton-grey: "#e3e8ee"
  ink-secondary: "rgb(11 31 63 / 0.74)"
  ink-quiet: "rgb(11 31 63 / 0.58)"
  hairline: "rgb(11 31 63 / 0.1)"
typography:
  display:
    fontFamily: "Archivo, Arial Narrow, system-ui, sans-serif"
    fontSize: "clamp(40px, 5.4vw, 76px)"
    fontWeight: 800
    lineHeight: 1.02
    letterSpacing: "-0.03em"
  headline:
    fontFamily: "Archivo, Arial Narrow, system-ui, sans-serif"
    fontSize: "clamp(32px, 3.9vw, 52px)"
    fontWeight: 800
    lineHeight: 1.06
    letterSpacing: "-0.028em"
  title-lg:
    fontFamily: "Archivo, Arial Narrow, system-ui, sans-serif"
    fontSize: "clamp(24px, 2vw, 28px)"
    fontWeight: 800
    lineHeight: 1.25
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Archivo, Arial Narrow, system-ui, sans-serif"
    fontSize: "clamp(19px, 1.5vw, 22px)"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "-0.012em"
  lead:
    fontFamily: "Public Sans, system-ui, sans-serif"
    fontSize: "clamp(17px, 1.35vw, 19px)"
    fontWeight: 400
    lineHeight: 1.6
  body:
    fontFamily: "Public Sans, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Public Sans, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "-0.005em"
rounded:
  tag: "6px"
  sm: "8px"
  md: "12px"
  card: "14px"
  pill: "999px"
spacing:
  s-1: "4px"
  s-2: "8px"
  s-3: "12px"
  s-4: "16px"
  s-5: "20px"
  s-6: "24px"
  s-8: "32px"
  s-10: "40px"
  s-12: "48px"
  s-16: "64px"
  s-20: "80px"
  s-24: "96px"
  s-32: "128px"
components:
  button-primary:
    backgroundColor: "{colors.action-red}"
    textColor: "{colors.card-white}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0 24px"
    height: "48px"
  button-primary-hover:
    backgroundColor: "{colors.action-red-bright}"
    textColor: "{colors.card-white}"
  button-primary-lg:
    backgroundColor: "{colors.action-red}"
    textColor: "{colors.card-white}"
    rounded: "{rounded.pill}"
    padding: "0 32px"
    height: "56px"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.swoosh-navy}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0 24px"
    height: "48px"
  button-quiet:
    backgroundColor: "transparent"
    textColor: "{colors.swoosh-navy}"
    typography: "{typography.label}"
    padding: "0 16px"
    height: "48px"
  card-raised:
    backgroundColor: "{colors.card-white}"
    textColor: "{colors.swoosh-navy}"
    rounded: "{rounded.card}"
    padding: "32px"
  card-raised-on-navy:
    backgroundColor: "{colors.navy-raised}"
    textColor: "{colors.card-white}"
    rounded: "{rounded.card}"
  corner-chip:
    backgroundColor: "{colors.well-grey}"
    textColor: "{colors.swoosh-navy}"
    rounded: "{rounded.md}"
    size: "40px"
  corner-chip-hover:
    backgroundColor: "{colors.action-red}"
    textColor: "{colors.card-white}"
  icon-well:
    backgroundColor: "{colors.well-grey}"
    textColor: "{colors.workshop-blue}"
    rounded: "{rounded.md}"
    size: "48px"
  tag:
    backgroundColor: "{colors.well-grey}"
    textColor: "{colors.ink-secondary}"
    rounded: "{rounded.tag}"
    padding: "0 8px"
    height: "24px"
  town-pill:
    backgroundColor: "{colors.card-white}"
    textColor: "{colors.swoosh-navy}"
    rounded: "{rounded.pill}"
    padding: "8px 16px"
  faq-item:
    backgroundColor: "{colors.card-white}"
    textColor: "{colors.swoosh-navy}"
    rounded: "{rounded.card}"
    padding: "16px 24px"
    height: "64px"
---

# Design System: Mastervice Autoshop

## Overview

**Creative North Star: "The Service-Centre Front Desk"**

The site behaves like the clean reception counter of a well-run service centre, not the greasy back bay. Everything a driver needs at the counter (the phone number, whether the shop is open right now, which branch is closer, what a PMS actually covers) sits within one thumb, on bright off-white paper, under deep navy taken from the swoosh in the Mastervice logo. It is bold and trustworthy first, with a layer of quiet, precise polish: soft raised cards, a chevron that grows into an arrow, a services deck that folds open.

Density is calm. Long pages are paced by alternating bands (service paper, cool band grey, deep navy) so each section reads as its own counter. The palette follows a strict 60/30/10 split: light surfaces dominate, navy carries the hero, the "why" band, the closing call and the footer, and the logo's red is spent only on things you press. The world deliberately refuses the auto-repair category default: no dark gritty garage, no gear icons, no cartoon cars.

The system was built to be read on a phone, outdoors, in sunlight. Contrast levels are fixed, text never sits on a busy photo without a navy scrim, and every tap target is at least 44px.

**Key Characteristics:**
- Light, high-contrast service-centre surfaces; navy as the structural colour; red only on actions.
- Archivo 800 headings in two tones (quiet phrase, then the phrase that matters at full strength).
- Borderless white cards lifted by a soft navy shadow with a real offset.
- One motion vocabulary: slow-settling ease, cards lift on hover, chevrons grow into arrows, headings glide in.
- Photos load behind a shimmering skeleton, never a blank hole.

## Colors

A cool, logo-derived palette: off-white and cool grey paper, deep swoosh navy, and a single saturated red held back for action.

### Primary
- **Logo Action Red** (`action-red`): Every primary button, the corner chip and the `+` chips on hover or press, the arrow inside text links, the focus ring on light surfaces, and the skip link. It is the shop's logo red and the only signal that says "press here".
- **Pressed-Lamp Red** (`action-red-bright`): The hover state of a primary button only, paired with a 1px lift and a warmer red shadow.

### Secondary
- **Swoosh Navy** (`swoosh-navy`): The 30% colour. Ink for all text on light surfaces, the background of the hero, the "why" band and the closing call, the active carousel dot, and text selection. Taken from the car swoosh in the logo.
- **Raised Navy** (`navy-raised`): Card surfaces and skeleton base when a section is navy, one step lighter than the band beneath.
- **Footer Navy** (`navy-deep`): The footer only, one step darker than swoosh navy so the page visibly ends.

### Tertiary
- **Workshop Blue** (`workshop-blue`): Quiet marks on light surfaces: checklist ticks, icon strokes inside icon wells, the PMS sheet check marks, and the soft glow behind the hero headline. The logo's teal-blue, darkened for contrast.
- **Workshop Blue on Navy** (`workshop-blue-on-navy`): The same role inside navy sections, where the darker blue would disappear.

### Status
- **Open Green** (`open-green`) and **Open Green on Navy** (`open-green-on-navy`): The "Open now" dot and its ping ring in the live status line. Meaning only; never decorative.

### Neutral
- **Service Paper** (`service-paper`): The page background and the scrolled-header frost (at 86% opacity).
- **Band Grey** (`band-grey`): Alternating section bands (PMS, FAQ) and the inset "towns" panel.
- **Card White** (`card-white`): Raised cards, the PMS sheet, FAQ items, town pills. One step lighter than the page so cards read without a border.
- **Well Grey** (`well-grey`): Chips, tags, icon wells and other recessed wells inside cards.
- **Skeleton Grey** (`skeleton-grey`): The shimmer base under photos, deck thumbnails and maps while they load.
- **Ink Secondary** (`ink-secondary`, 6.6:1 on paper): Body copy, leads, list text.
- **Ink Quiet** (`ink-quiet`, 4.0:1 on paper): The quiet half of two-tone headings and underline colours. Large text only.
- **Hairline** (`hairline`): Dividers between list rows, between consecutive sections, and the scrolled header's bottom edge.

On navy sections the three text levels flip to white at the same 100 / 74 / 58% steps, the hairline becomes white at 12%, and the card surface becomes Raised Navy.

### Named Rules
**The Red Means Press Rule.** Logo red appears only on things a visitor can press (buttons, chips and `+` chips in their hover or press state, the arrow inside a link, the focus ring). Two sanctioned exceptions, both inherited from the brand or the house kit: the short red tick in the logo mark, and one of the two drifting glows behind the closing call. Nothing informational is ever red.

**The 60/30/10 Rule.** Light paper and greys carry about 60% of the page, swoosh navy about 30%, logo red about 10% or less. If a screen looks red, an action has been diluted.

**The Meaning-Only Green Rule.** Green exists for one fact: the shop is open right now. A closed shop shows a neutral grey dot.

## Typography

**Display Font:** Archivo (with Arial Narrow, system-ui fallback), self-hosted, weights 600 to 800
**Body Font:** Public Sans (with system-ui fallback), self-hosted, weights 400 to 600

**Character:** Archivo at 800 with tight negative tracking is a confident, slightly condensed grotesque that feels like signage on a service bay; Public Sans is a plain, civic, highly legible text face that reads well in sunlight on a small screen.

### Hierarchy
- **Display** (800, clamp 40 to 76px, 1.02): The hero headline only. Two-tone, with the full-strength phrase on its own line.
- **Headline** (800, clamp 32 to 52px, 1.06): Section headings, always two-tone. The closing call scales it up to clamp(36px, 5vw, 68px) with a 16ch measure.
- **Title Large** (800, clamp 24 to 28px): The heading inside an open services deck card.
- **Title** (700, clamp 19 to 22px, 1.25): Card and list-item headings (branches, hours, "why" points). FAQ questions use the same face at 18px (17px on phones).
- **Lead** (400, clamp 17 to 19px, 1.6): The one-paragraph intro under a heading, capped at 52 to 62ch.
- **Body** (400, 17px desktop, 16px under 860px, 1.6): All running text, capped at 62ch. Text inside cards drops to 16px.
- **Label** (600, 16px, 1): Buttons and text links; 15px in the header nav and town pills.
- No uppercase tracked labels anywhere: footer column headings are Archivo 700 17px in sentence case. (Uppercase labels read as eyebrows, which the house rules ban.)

### Named Rules
**The Two-Tone Heading Rule.** Every section heading is one sentence in one font, split into a quiet phrase (Ink Quiet) and the phrase that matters at full strength (Swoosh Navy, or white on navy). Never a second colour, never a second font, never gradient text.

**The Two Faces Rule.** Archivo is for headings, the brand name, FAQ questions and deck tab names. Everything else, including buttons, is Public Sans.

## Layout

A single long page on a centred container (max 1200px, gutters clamp(16px, 5vw, 48px)). Sections breathe with clamp(80px, 10vw, 128px) of vertical padding; section headings sit in a block capped at 720px with clamp(40px, 5vw, 64px) below. Every gap is a multiple of 4px from the `s-*` scale.

Two-column sections use asymmetric splits: 5fr / 6fr (PMS sheet, "why") and 5fr / 7fr (FAQ), with a clamp(40px, 6vw, 96px) gap. On the PMS section the heading column is sticky under the header. The hero is a navy panel with the copy in the left ~46% and a full-height photo filling the rest, joined by a navy scrim.

The fixed header is 72px (64px under 860px): transparent with white text over the hero, then frosted Service Paper with navy text once scrolled. Breakpoints: 1040px (tighter nav), 960px (two-column sections stack), 900px (services deck switches from folding row to swipe carousel), 860px (header collapses to Call button plus menu), 760px (hero stacks photo-over-copy, buttons go full width, branches stack), 370px (brand mark hides).

### Named Rules
**The Alternating Band Rule.** Consecutive sections alternate Service Paper, Band Grey and Swoosh Navy, so the eye always knows where one counter ends; two adjacent light sections also get a hairline between them.

**The One-Thumb Rule.** On phones the Call button is always in the header, and every tap target is at least 44px tall.

## Elevation & Depth

A lifted system on light surfaces: depth comes from soft navy shadows with a genuine downward offset, never from borders. Cards rest at one level and rise to a second on hover. On navy, the shadow turns black and gains a faint top inner highlight so cards still read. Light is the other depth source: a blue radial glow behind the hero headline and two blurred, slowly drifting glows (accent red and workshop blue) behind the closing call.

### Shadow Vocabulary
- **Lift** (`0 12px 32px -12px rgb(11 31 63 / 0.18), 0 2px 6px -1px rgb(11 31 63 / 0.08)`): Every resting card: deck cards, PMS sheet, branch cards, hours card, FAQ items, maps, the "why" photo.
- **Lift High** (`0 24px 48px -16px rgb(11 31 63 / 0.26), 0 4px 10px -2px rgb(11 31 63 / 0.1)`): Hovered clickable cards and folded deck tabs, paired with a 4px rise.
- **Lift on Navy** (`0 1px 0 rgb(255 255 255 / 0.07) inset, 0 12px 32px -12px rgb(0 0 0 / 0.6), 0 2px 6px -1px rgb(0 0 0 / 0.3)`): Cards inside navy sections.
- **Action Glow** (`0 1px 0 rgb(255 255 255 / 0.22) inset, 0 6px 16px -6px rgb(201 5 19 / 0.55)`): Primary buttons; deepens to `0 10px 22px -8px` at 0.6 on hover.
- **Pill Rest** (`0 1px 2px rgb(11 31 63 / 0.08)`): Small pills sitting on Band Grey.

### Named Rules
**The Lift-Not-Line Rule.** A card is separated from the page by colour step and shadow, never by a border. Hairlines are for dividing rows inside a card or sections from each other.

**The Hover Lifts Rule.** Anything clickable that looks like a card rises 4px to Lift High on hover and dips slightly on press (translateY(-1px) scale(0.995)).

## Shapes

Gently rounded, never sharp and never blobby. Content containers (cards, photos, maps, FAQ items) use a 14px radius; small square icon containers (corner chips, `+` chips, icon wells, deck thumbnails) use 12px; tags use 6px; the skip link uses 8px. Pills (999px) are reserved for buttons, the mobile menu button and town pills, so a fully rounded shape always means "tap me" or "a place". Photos are clipped to their container's radius and cropped with object-fit cover. Checklist ticks are drawn as a rotated two-sided stroke in Workshop Blue, not glyphs.

### Named Rules
**The Soft Square Chip Rule.** Every icon-only affordance is a 40px soft square (12px radius) on Well Grey; only buttons and pills are fully round.

## Components

### Buttons
Confident, pill-shaped and warm to the touch.
- **Shape:** Fully rounded pill (999px), minimum 48px tall (56px for the large hero and closing-call size, 44px in the header).
- **Primary:** Logo Action Red with white Label text, 24px side padding (32px large), an optional 18px stroke icon (phone) or chevron, and the Action Glow shadow.
- **Hover / Focus:** Hover brightens to Pressed-Lamp Red and rises 1px; press scales to 0.98. Focus shows a 2px Action Red outline offset 3px (white on navy).
- **Ghost:** Transparent with a 1px inset ring in Hairline (white at 32% on navy); hover adds a faint tint and a stronger ring. Used for the secondary "Message us on Facebook" action.
- **Quiet:** Text-only with an Ink Quiet underline that darkens on hover. Used for "Or call ..." beside a primary.

### Text Links (chevron to arrow)
Label-weight navy text with a 16px red chevron. On hover, focus or press the chevron's shaft draws in (stroke-dashoffset over 0.35s) and the head slides 2px, so `>` becomes `->`. The same arrow lives inside buttons and clickable cards.

### Corner Chip
A 40px Well Grey soft square pinned 20px from the top-right of a clickable card, holding a two-part expand icon. When the card is hovered, focused or pressed the chip turns Action Red with white icon, scales to 1.08, and the two halves of the icon spread 1.5px apart.

### Cards / Containers
- **Corner Style:** 14px.
- **Background:** Card White on light sections, Raised Navy on navy sections; the "towns" panel is the inverse (Band Grey inset on paper).
- **Shadow Strategy:** Lift at rest, Lift High on hover for clickable cards (see Elevation & Depth).
- **Border:** None.
- **Internal Padding:** 32px (24px on phones); clickable cards reserve an extra 48px on the right for the corner chip.

### Tags and Pills
- **Tag:** 24px tall, 6px radius, Well Grey with Ink Secondary 12px/600 text, set inline after a card title ("Main branch").
- **Town pill:** Card White pill with 15px/500 navy text and Pill Rest shadow, wrapped in a flowing row.

### FAQ Items
Each question is its own raised 14px card (64px minimum tall) with an Archivo 18px/700 question and a 40px `+` soft-square chip on the right. Opening the item collapses the plus's vertical stroke into a minus; the chip turns Action Red on hover or press.

### Navigation
Header nav links are Public Sans 15px/500 at 80% opacity, rising to full on hover, with a compact red Call button at the end. Under 860px the nav becomes a full-screen Service Paper sheet that fades and slides down 8px, with 20px Archivo links on hairline rows and a 56px Call button; the two-line menu icon morphs into an X.

### Services Deck (signature)
On desktop, one service card is open and the other four fold to 88px strips holding a 56px thumbnail, the service name set vertically, and a `+` chip. Clicking a strip animates the widths over 0.8s with the slow-settle ease while the panel content cross-fades. Folded strips lift on hover and their `+` chip turns red. On phones the deck becomes a scroll-snapped swipe row (cards 86% wide so the next one peeks in) with 24px bar dots below. Without JavaScript the cards simply stack.

### PMS Sheet
A single raised card reading like a printed job sheet, with no title of its own (the section heading names it): rows divided by hairlines, each led by a 24px Well Grey box holding a Workshop Blue check.

### Live Status Line
A 10px dot plus a sentence from the Asia/Manila clock ("Open now until 5:00 PM", "Opens 8:00 AM"). When open, the dot is Open Green and emits a 2.4s ping ring. Appears in the hero and the hours card.

### Skeletons
Photos, deck thumbnails and maps sit on a Skeleton Grey base (Raised Navy inside navy sections) with a diagonal white shimmer sweeping every 1.4s; the image fades in over 0.6s and the shimmer stops once it has loaded.

## Do's and Don'ts

### Do:
- **Do** keep logo red on pressable things only (The Red Means Press Rule), and keep the phone Call button one tap away on every viewport.
- **Do** split every section heading into a quiet phrase and a full-strength phrase in the same font and weight.
- **Do** raise cards with the Lift shadow and a one-step lighter surface instead of a border.
- **Do** alternate Service Paper, Band Grey and Swoosh Navy bands down the page.
- **Do** put a navy scrim between any photo and the text over it.
- **Do** use the slow-settle ease (cubic-bezier(0.16, 1, 0.3, 1)) for every state change, and drop all motion under prefers-reduced-motion.
- **Do** draw icons as 1.6 to 1.75 stroke line SVGs inside soft-square wells.
- **Do** show a shimmering skeleton wherever an image or map will load.

### Don't:
- **Don't** use red for information, decoration, prices or emphasis; the only non-action reds are the logo-mark tick and the closing call's drifting glow.
- **Don't** fall back on the category default: dark gritty garage textures, gear icons, cartoon cars.
- **Don't** add eyebrow or kicker labels above headings.
- **Don't** use gradient text, grain, or a coloured bar down one side of a card.
- **Don't** use hard, zero-blur offset shadows; every shadow here is soft and navy-tinted.
- **Don't** use blur as decoration; the only backdrop blur is the scrolled header's legibility frost.
- **Don't** use emoji or icon fonts as icons.
- **Don't** set body copy in Ink Quiet; it is for large heading text only.
- **Don't** use green for anything except the open status.
