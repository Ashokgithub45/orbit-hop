---
name: Orbit Hop
description: A one-thumb orbit game played inside the light a turning night-light throws on a bedroom wall.
colors:
  wall: "#140e11"
  plaster: "#241a1f"
  shadow: "#0b0709"
  cream-beam: "#fff1d6"
  amber-gel: "#f2a541"
  rose-gel: "#e2557a"
typography:
  display:
    fontFamily: "Stardos Stencil, Georgia, serif"
    fontSize: "66px"
    fontWeight: 400
    lineHeight: 1
  display-loss:
    fontFamily: "Stardos Stencil, Georgia, serif"
    fontSize: "44px"
    fontWeight: 400
    lineHeight: 1
  score:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "28px"
    fontWeight: 600
    lineHeight: 1
  score-best:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "18px"
    fontWeight: 500
    lineHeight: 1
  body:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "16px"
    fontWeight: 500
    lineHeight: 1.3
  label:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "15px"
    fontWeight: 500
    lineHeight: 1.4
rounded:
  full: "50%"
spacing:
  edge: "24px"
  hud-gap: "24px"
components:
  hud-score:
    textColor: "{colors.amber-gel}"
    typography: "{typography.score}"
  hud-label:
    textColor: "{colors.cream-beam}"
    typography: "{typography.label}"
  sound-button:
    backgroundColor: "transparent"
    textColor: "{colors.cream-beam}"
    rounded: "{rounded.full}"
    size: "44px"
---

# Design System: Orbit Hop

## Overview
**Creative North Star: "The Star Projector"**

Orbit Hop is light thrown by a turning night-light onto a dark bedroom wall, and the game is played inside the projection. Everything on screen is either gel light or the absence of it. The rings are projected bands, the stars are star-shaped cut-outs of amber light, the player is the brightest pinhole, and danger is a hard cast shadow. The generative "dream silk" survives as light leaking through the lamp's pierced drum, and the wall keeps a fading afterimage of your path.

This replaces a purple nebula with neon glow, which the user rejected as busy, generic space, childish, and cold. The world refuses neon on black, glow halos, gradient text and more than two gel colours.

**Key Characteristics:**
- Warm dark plaster ground, never black space.
- Two gels (amber, rose) plus cream beam light; nothing else glows.
- Danger reads as absence of light: rocks are near-black shadows.
- Stencil display type, because the letters are light through cut-outs.
- The lamp sits at the bottom in the thumb zone and throws a cone up the wall.

## Colors
A night-light palette: one warm dark ground, one beam, two gels, one shadow.

### Primary
- **Cream Beam** (#fff1d6): the player, the rings, title letters, all instructional text. The colour of the lamp itself.

### Secondary
- **Amber Gel** (#f2a541): reward. Stars, the score, the +1, the lamp's cone and the pool of light around the rings.

### Tertiary
- **Rose Gel** (#e2557a): the second gel only. Title fringe, alternate holes in the drum, a share of the silk. Never used for meaning.

### Neutral
- **Wall** (#140e11): the page ground, the edges of the wall where the light falls off.
- **Plaster** (#241a1f): the lit centre of the wall's radial falloff.
- **Shadow** (#0b0709): rocks and their shards. Danger.

### Named Rules
**The Two Gels Rule.** Light comes in cream, amber and rose only. A new colour means a new gel in the lamp, and the lamp has two.

**The Shadow Is Danger Rule.** Anything that hurts the player is drawn as shadow (#0b0709), never as a coloured light, so danger never competes with reward for brightness.

## Typography
**Display Font:** Stardos Stencil 400, Georgia fallback. Stencil letterforms read as light passed through a cut sheet.
**Body Font:** the device's system font (system-ui). Plain and familiar, so the display face carries the character.

### Hierarchy
- **Display** (400, min(66px, 15vw), line-height 1): the title "Orbit Hop", projected with a 1px amber left fringe and rose right fringe at 40%.
- **Display, loss** (400, min(44px, 9.5vw)): "The dream shattered".
- **Score** (600, 28px, tabular figures): the live star count in amber.
- **Best score** (500, 18px, tabular figures): cream at 78%.
- **Body** (500, 16px): the dream number and the loss summary, cream at 78%.
- **Label** (500, 15px): HUD labels and the instruction above the lamp, cream at 70%; the instruction above the lamp is 78%.

## Layout
Full-bleed canvas. The vertical layout has three bands:
- A title band takes `clamp(22% of height, 96px, 200px)`.
- The rings sit in the space between the title band and the lamp, with 35% of any spare height above them and 65% below, where the beam fills it. The outer radius is min(40% of width in portrait or 33% of the short side in landscape, half the free height). The inner radius is 52% of the outer.
- The lamp takes `clamp(11% of height, 40px, 96px)` at the bottom, with the instruction just above it.

The HUD sits 20px from the top and 24px from the left, with 24px between items; the sound button sits 12px from the top-right corner.

## Elevation & Depth
No shadows in the CSS sense. Depth is additive light ('lighter' compositing) over a dark ground, plus true shadow for rocks.
- **Penumbra:** rocks carry a 1.35× outer shape at 40% shadow opacity, stretched 1.3× away from the lamp.
- **Projected edge:** light shapes carry at most a 1–2px soft edge. There are no halos.

**The No Halo Rule.** A projector gives a crisp edge. Light never wears a wide soft glow; the brightest thing is bright, not blurry.

## Shapes
Circles and stars. The rings are full arcs, the player is a disc, stars are five-point cut-outs with a 0.45 inner ratio, and rocks are irregular heptagons. The lamp is a drum with a domed top and three rows of pierced holes that slide as it turns.

## Components
- **Sound button:** a 44×44 round hit area with a transparent background and a stroked 24px SVG speaker in cream. Muted state shows a cross and drops to 55% opacity. Focus shows a 2px amber outline offset by 2px. On a mouse, hover turns it amber; a press scales it to 0.95 over 160ms on `cubic-bezier(.23,1,.32,1)`.
- **HUD:** cream labels at 70% opacity. The score is in amber and pops to 1.15× scale over 0.22s on `cubic-bezier(.16,1,.3,1)`.
- **Signature: the lamp.** A brass drum with an amber-and-rose pierced pattern that turns. It dims in two stutters on a crash, instead of flashing.
- **Title entrance:** the menu and loss titles fade in and rise 8px over 250ms, ease-out. Under reduced motion they only fade.
- **Signature: the hint arrow.** Shown on the menu only, and still: a projected cream arrow from the outer ring to the inner ring that teaches the hop without words.

## Do's and Don'ts
### Do:
- **Do** draw all reward in Amber Gel (#f2a541) and all danger as Shadow (#0b0709).
- **Do** keep the player the brightest light on screen; dim the rings (26% active, 12% idle) before brightening anything else.
- **Do** show impact by dimming the lamp, never with a white flash.
- **Do** use Stardos Stencil for display and the system font for everything else.
### Don't:
- **Don't** add a third gel colour or any cyan, violet or neon.
- **Don't** put wide glow halos on lights; keep edges within 1–2px.
- **Don't** use gradient-filled text or unicode glyphs as icons.
- **Don't** add looping decoration; only the lamp's drum turns. Under reduced motion the drum stops and the silk settles into a still image after 3 seconds.
