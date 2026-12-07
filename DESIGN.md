---
name: Bianca Mariah · Festa das Fadas
description: A birthday invitation built as the birthday girl's dress, scrolled from bodice to hem over an amethyst night.
colors:
  night: "#3b2463"
  night-2: "#4a2e78"
  ink: "#2a1748"
  ink-soft: "#4b3470"
  lace: "#efe8ff"
  paper: "#fdfaff"
  lilac: "#bba6ec"
  lilac-deep: "#7c5cc9"
  satin-hi: "#e3d8ff"
  satin: "#a58ae6"
  satin-lo: "#6f4fbf"
  satin-button-top: "#7354c8"
  satin-button-base: "#5a3aa8"
  pink: "#f6b8da"
  sky: "#abd6f4"
  mint: "#bdeedd"
  butter: "#fbe6ad"
  bodice-pink: "#f3b6d9"
  bodice-lilac: "#dcc3f2"
  photo-well: "#efe7fb"
  fine-print: "#b9a9d9"
typography:
  display:
    fontFamily: "Borel, cursive"
    fontSize: "clamp(2.3rem, 11.4vw, 5rem)"
    fontWeight: 400
    lineHeight: 1.12
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Borel, cursive"
    fontSize: "clamp(2.2rem, 8vw, 3.2rem)"
    fontWeight: 400
    lineHeight: 1.15
  fact-hero:
    fontFamily: "Nunito, ui-rounded, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(2.05rem, 9.6vw, 4.4rem)"
    fontWeight: 1000
    lineHeight: 1
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Nunito, ui-rounded, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(1.9rem, 8vw, 2.8rem)"
    fontWeight: 1000
    lineHeight: 1.05
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Nunito, ui-rounded, Segoe UI, system-ui, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 700
    lineHeight: 1.55
  label:
    fontFamily: "Nunito, ui-rounded, Segoe UI, system-ui, sans-serif"
    fontSize: "1.02rem"
    fontWeight: 900
    lineHeight: 1
  size-key:
    fontFamily: "Nunito, ui-rounded, Segoe UI, system-ui, sans-serif"
    fontSize: "0.78rem"
    fontWeight: 800
    letterSpacing: "0.14em"
rounded:
  sash: "6px"
  photo: "10px"
  link-chip: "14px"
  pill: "999px"
spacing:
  tier-overlap: "-2.75rem"
  tier-pad-top: "clamp(4.5rem, 14vw, 5.5rem)"
  tier-pad-bottom: "clamp(4.25rem, 13vw, 5.25rem)"
  tag-gap-row: "2.4rem"
  tag-gap-col: "clamp(.8rem, 3vw, 1.6rem)"
components:
  button-satin:
    backgroundColor: "{colors.satin-button-base}"
    textColor: "{colors.paper}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: ".8rem 1.5rem"
    height: "52px"
  button-ghost:
    backgroundColor: "rgba(255,255,255,.6)"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: ".8rem 1.5rem"
    height: "52px"
  button-lace:
    backgroundColor: "{colors.lace}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: ".8rem 1.5rem"
    height: "52px"
  ribbon-cta:
    backgroundColor: "{colors.satin-button-base}"
    textColor: "{colors.paper}"
    typography: "{typography.label}"
    padding: ".9rem 2.3rem"
    height: "54px"
  hang-tag:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    padding: "1.5rem .7rem .8rem"
  link-chip:
    backgroundColor: "#e4d9fb"
    textColor: "{colors.ink}"
    rounded: "{rounded.link-chip}"
    height: "48px"
  size-label:
    backgroundColor: "{colors.satin-button-base}"
    textColor: "{colors.paper}"
    rounded: "{rounded.sash}"
    padding: "1rem 1.6rem 1.05rem"
  time-pill:
    backgroundColor: "rgba(255,255,255,.55)"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: ".35rem 1.1rem .35rem .8rem"
---

# Design System: Bianca Mariah · Festa das Fadas

## Overview

**Creative North Star: "The Dress at Night"**

The page is the birthday girl's party dress, worn at a 19h30 party. Scrolling travels down the gown: a pink satin bodice carries her name, a lilac satin sash and bow carry the confirm action, and the skirt is one continuous trapezoid of layered pastel tulle that widens tier by tier until a guipure lace hem closes it. The deep amethyst night behind the dress is what makes the pastels glow; it is ground, never a panel color.

Everything is dressmaking material rendered in CSS and inline SVG: satin is a sheen gradient with a white highlight band, tulle is two translucent gradient sheets with a multiply blend, a 5px net dot and gathered pleat stripes, lace is a repeating SVG scallop and floral pattern, and five-petal flower appliqués mark sections. Facts stay in a heavy rounded sans that reads at a glance; the looping script is reserved for the name, the section names and the closing line. Motion is soft and slow: drifting fairy-dust sparkles, tiers that unfurl from the waist, a bow that ties itself on tap.

The world rejects the category default it replaced: a cartoon fairy header over three white info cards.

**Key Characteristics:**
- One continuous garment silhouette, narrow at the waist and wide at the hem, centered on the night.
- Material-first surfaces: satin, tulle, lace, appliqué, paper hang-tags. No generic cards.
- Script for names, heavy rounded sans (weights 700 to 1000) for every fact.
- Pastel rainbow (lilac, pink, sky, mint) only inside the dress; the night stays dark.
- Depth from soft drop shadows and translucent layering, never hard edges.

## Colors

A pastel tulle rainbow and lilac satin glowing against one deep amethyst night.

### Primary
- **Bow Satin** (satin-hi, satin, satin-lo): the three stops of the satin sheen. Used for the bow, the sash and the hang-tag strings. Satin always runs as a gradient (lo → mid → hi → mid → lo) with a white highlight band at the top edge.
- **Button Satin** (satin-button-top to satin-button-base): the deeper, text-bearing satin. Fills the ribbon CTA, the solid buttons and the size label, so white text holds contrast.
- **Lilac Deep** (lilac-deep): the inline accent on light surfaces: countdown number, "Ver na Shein" links, link-chip arrows, the bodice lace columns.

### Secondary
- **Tulle Pink** (pink), **Tulle Sky** (sky), **Tulle Mint** (mint), **Tulle Lilac** (lilac): the four pastel threads of the skirt. They appear mixed in tier gradients, in sparkle colors and in flower centers, never as flat panel fills. The tier gradients use close tints of these (for example #c7b2f0, #f3c4de, #b9d9f6, #c3eadb) cycled across 90deg.
- **Bodice Pink to Lilac** (bodice-pink, bodice-lilac): the bodice's vertical satin gradient, from #f9c9e3 at the neckline through bodice-pink to bodice-lilac at the waist.

### Tertiary
- **Butter Glow** (butter): the focus ring color, and one of the fairy-dust sparkle colors. Nothing else.

### Neutral
- **Amethyst Night** (night): the page ground and theme color, washed by three faint radial glows of pink, sky and mint at 14 to 22% opacity.
- **Night Shadow** (night-2): the punched hole in each hang-tag.
- **Ink** (ink): all text on light surfaces, and the outer outline of the script name.
- **Ink Soft** (ink-soft): secondary text on tulle (weekday, address, intros, countdown sentence).
- **Lace White** (lace): text on the night (finale), the lace hemline, and the top of the light finale button.
- **Hang-tag Paper** (paper): the hang-tag card face.
- **Photo Well** (photo-well): the placeholder behind product photos.
- **Fine Print** (fine-print): the small recap line on the night.

### Named Rules
**The Night Stays Night Rule.** Pastels live inside the dress (bodice, sash, tiers, tags) and in sparkles. The ground is always amethyst night; never lighten it into a pastel page.

**The Satin Carries the Action Rule.** Text-bearing actions are deep satin (#5a3aa8 to #7d5fd0) with white type. Pale satin (satin-hi to satin) is ornament only and never carries text.

## Typography

**Display Font:** Borel (self-hosted, with cursive fallback)
**Body Font:** Nunito variable 200 to 1000 (self-hosted, with ui-rounded, Segoe UI, system-ui, sans-serif)

**Character:** A looping, upright schoolbook script paired with a soft, very heavy rounded sans. The script is the child's name and the party's voice; the sans is the facts, set heavy enough to read on moving tulle.

### Hierarchy
- **Display** (Borel 400, clamp(2.3rem, 11.4vw, 5rem), 1.12): the name only, one word per line, with a double outline: an outer ink stroke (.24em) and an inner lilac-deep stroke (.13em) drawn by stacked pseudo-elements behind a near-white fill. The medallion numeral reuses Borel with a single ink stroke.
- **Headline** (Borel 400, clamp(2.2rem, 8vw, 3.2rem), 1.15): section names inside the tiers (Quando, Onde, Presentes) and, in pink, the finale line.
- **Fact Hero** (Nunito 1000, clamp(2.05rem, 9.6vw, 4.4rem), 1, -0.03em): the date. **Title** (Nunito 1000, clamp(1.9rem, 8vw, 2.8rem), 1.05, -0.02em): the venue.
- **Body** (Nunito 700, 1.0625rem base, 1.55): intros and sentences, capped at 22ch to 40ch with balanced or pretty wrapping.
- **Label** (Nunito 900, 1.02rem to 1.1rem): buttons, fact lines, link chips, "Ver na" links. Numbers use tabular figures.
- **Size Key** (Nunito 800, .78rem, .14em tracking, uppercase): only the keys inside the size label, imitating a garment label.

### Named Rules
**The Script Is for Names Rule.** Borel sets names: the child, the sections, the closing wish. Dates, times, places, sizes and every action are Nunito.

**The Heavy Facts Rule.** Facts never drop below weight 700; key facts sit at 900 to 1000 so they survive the tulle texture behind them.

## Layout

A single centered column shaped as a dress. The bodice is min(max(72vw, 262px), 560px) wide; the sash is 18px wider; below it, three tiers form one continuous trapezoid whose top and bottom half-widths (--t, --b) chain from each tier into the next (waist ≈ bodice width, then min(390px, 45vw), min(490px, 49vw), finally 50% of a container capped at 1120px). Tiers overlap by 2.75rem so each sheer hem lies over the next tier. Tier content width follows the trapezoid's average width minus clamp(2.6rem, 11vw, 6rem), so text never touches the slanted edges.

Vertical rhythm is generous and fluid: tier padding clamp(4.5rem, 14vw, 5.5rem) top and clamp(4.25rem, 13vw, 5.25rem) bottom, the first tier deeper (clamp(8.25rem, 30vw, 9rem)) to clear the bow. The gift rail is an auto-fill grid: two columns on a phone (min(46%, 210px)), three or more from 760px (200px minimum), with 2.4rem row gaps to leave room for the hanging strings. At 760px and up, tiers gain clamp(3rem, 8vw, 6rem) side padding. The facts line sits directly under the bow so date, time and place show in the first phone viewport.

## Elevation & Depth

Depth is physical layering: garment pieces overlap (bodice under shoulder flowers, sash over the bodice, tier over tier), each lifted by soft, low-opacity, downward drop shadows tinted with night or ink. Translucency does the rest: tulle sheets multiply-blend, tier hems fade sheer, and glows wash the night. There are no hard or offset shadows.

### Shadow Vocabulary
- **Garment lift** (`box-shadow: 0 30px 60px -20px rgba(10,4,24,.6)`): the bodice over the night.
- **Sash** (`box-shadow: 0 10px 18px -8px rgba(10,4,24,.6)`): the satin band.
- **Bow and ribbon** (`filter: drop-shadow(0 12px 14px rgba(10,4,24,.5))`): shaped satin pieces, as filters so the silhouette casts.
- **Button** (`box-shadow: 0 12px 20px -10px rgba(42,23,72,.8), inset 0 1px 0 rgba(255,255,255,.35)`): solid satin buttons; the inset line is the sheen.
- **Hang-tag** (`filter: drop-shadow(0 10px 12px rgba(42,23,72,.28))`): paper tags on tulle.
- **Appliqué** (`filter: drop-shadow(0 5px 6px rgba(42,23,72,.35))`): flowers stitched onto fabric.

### Named Rules
**The Soft Fall Rule.** Every shadow falls downward, blurred and negatively spread, tinted night (10,4,24) or ink (42,23,72). If a shadow has a visible edge, it is wrong for this world.

## Shapes

Shapes are garment cuts, not boxes. The bodice has a sweetheart curve (border-radius 46% 46% 10px 10px / 18% 18% 10px 10px) with a neckline scooped by a radial mask. The skirt tiers are clip-path trapezoids whose bottom edges carry a sheer scalloped hem (27px repeat of 13.5px circles, mask-drawn, the last tier opaque). The ribbon CTA is a banner with notched tails (16px V-cuts each end). Hang-tags are clipped tag shapes with chamfered top corners and a punched hole, tilted a degree either way. Soft curves appear only where the object is soft: pill buttons and the time pill (999px), link chips (14px), product photos (10px), the satin sash and size label (6px). Lace (vertical columns, trail down the skirt, horizontal hemline) is SVG pattern, never a CSS border.

## Components

### Buttons
Tactile satin, pressed by touch.
- **Shape:** full pill (999px), minimum 52px tall.
- **Satin (primary in-page):** a vertical gradient from satin-button-top to satin-button-base, white Nunito 900 label, a 20px line icon before it.
- **Ghost:** 60% white over the tulle, ink label, a 2px inner lilac ring; for secondary actions such as adding to the calendar.
- **Lace (on the night):** a white-to-lace gradient with ink text, for the closing confirm.
- **Hover / Active:** lift 2px with a deeper shadow over .3s on the ease-out curve; press 1px down. Focus is a 3px butter outline offset 4px.

### Sash and Bow Ribbon CTA (signature)
The primary action is the dress's own sash. A 46px satin band crosses the waist; an SVG satin bow sits on it, and the button is the ribbon falling from the knot: deep satin gradient, notched tails, white Nunito 900 label with the WhatsApp glyph, minimum 54px tall. Hover tilts the bow (scale 1.05, rotate -2deg) and lifts the ribbon 2px. On tap, the bow plays a squash-and-stretch "tie" (.6s) and releases a burst of fairy dust before WhatsApp opens. Focus draws the butter outline around the ribbon only.

### Tulle Tier (signature)
A section is a tier of skirt: a trapezoid of two stacked tulle sheets (90deg pastel gradient with net dots, pleat stripes and a top sheen, under a 97deg second sheet at 42% multiply), a faint white lace trail running down the left edge, a flower appliqué and a script headline at the top, and a sheer scalloped hem that overlaps the next tier. Tiers entering the viewport unfurl from the waist: scaleY(.9) plus a slight blur and desaturation easing to rest over 1.2s.

### Hang-tag Gift Item
Each gift is a paper hang-tag hung on a satin string: paper face, chamfered top, a punched hole ringed in pale lilac, a 3:4 product photo in a 10px well, a Nunito 800 title and a lilac-deep "Ver na [store]" link with an arrow. Tags hang at -1.2deg, 1.4deg or -0.4deg in a 3-step cycle; hover or focus straightens and lifts them 4px, and the photo zooms 4%. Focus draws a 3px ink frame around the whole tag.

### Grouped Link Tag
Items without a photo share one wide hang-tag per store (max 560px, spans the grid), headed by a flower appliqué and a count title, with a 3-column grid of link chips: 48px tall, 14px radius, a pink-to-lilac 160deg gradient with a thin lilac inner ring, ink Nunito 900 text and a small lilac-deep arrow.

### Size Label
Sizes are a sewn-in garment label: deep satin rectangle (6px radius) with a dashed white stitch line inset 6px, uppercase tracked keys in satin-hi over heavy white values, laid out as a 2-column grid.

### Flower Appliqué and Medallion
The five-petal flower (lilac petals with a pink center, or pink petals with a lilac center) marks each section at 54px, sits on the shoulders at 66 to 128px, and forms the age medallion, slowly rotating (40s) behind the Borel numeral.

### Fairy Dust
A fixed canvas of four-point sparkles in pink, lilac, sky, mint, butter and white drifts upward and twinkles; a burst reuses it. Off entirely under reduced motion, along with unfurl, spin and hover transitions.

## Do's and Don'ts

### Do:
- **Do** build new surfaces as pieces of the dress (satin, tulle, lace, appliqué, tags), centered on the amethyst night (#3b2463).
- **Do** carry text-bearing actions on deep satin (#5a3aa8 to #7354c8) with white Nunito 900, at least 52px tall.
- **Do** set every fact in Nunito at weight 700 or above, and reserve Borel for names and section names.
- **Do** keep shadows soft, downward and tinted night or ink, as in the Shadow Vocabulary.
- **Do** use the one ease-out curve (cubic-bezier(.16,1,.3,1)) for every transition and keep motion slow, with a full reduced-motion fallback.
- **Do** draw lace and flowers as inline SVG patterns and symbols.

### Don't:
- **Don't** put pastel tulle colors on the page ground, or flatten them into single-color panels; tulle is always layered gradient.
- **Don't** use pale satin (#e3d8ff to #a58ae6) behind text.
- **Don't** use hard-edged or offset shadows, or plain white rectangular cards; a container is a garment piece or a hang-tag.
- **Don't** set dates, times, addresses or buttons in the script face.
- **Don't** fall back to the category default this world replaced: a cartoon fairy header over white info cards.
