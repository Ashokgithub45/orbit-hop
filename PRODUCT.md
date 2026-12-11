# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Casual players on a phone, playing in short breaks (a minute or two at a time), tapping with one thumb. Desktop keyboard play is supported but secondary.

## Product Purpose
Lamplight Hop is a one-button arcade game: a dot circles a sun on one of two orbits, and the player taps to hop between them to catch stars and avoid rocks. Success is a run that reads instantly on a small screen, feels good to play, and makes the player want one more go.

## Positioning
Every run is its own numbered dream: a seeded generative "silk" sky that is different each run and reacts to play (stars stitch gold threads, a crash scatters them).

## Operating Context
Played in a mobile browser in short sessions, often portrait, sometimes with sound off. Runs typically last 25 to 50 seconds; restarting should be immediate.

## Capabilities and Constraints
- Single HTML file (`index.html`), canvas 2D, no external assets or network (fonts are embedded in the file).
- Input: tap/click, Space, arrow keys; M mutes.
- Game feel layer: trauma shake, 0.12 s hit-stop on crash, eased hop with squash and stretch.
- Difficulty ramps with time survived and stars caught.
- Best score saved in localStorage when the browser allows it.

## Brand Commitments
Must keep (confirmed by the user):
- The name **Lamplight Hop**.
- The **dream theme**: numbered runs ("Dream no. 4821") and the loss line "The dream shattered".
- The **generative silk sky** that reacts to stars and crashes.
- The **generated sound design** (ambient pad, chimes, hop and crash sounds).

## Evidence on Hand
None: no screenshots for stores, testimonials or player data. Do not invent any.

## Product Principles
- Readable at a glance on a phone: the player, a reward and a danger must never be confused.
- One more go: losing and restarting take seconds.
- Each dream is unique, and play leaves marks on it.

## Accessibility & Inclusion
Respect reduced motion (no shake, softer flash). Keep flashes under three per second. Space and tap both work; sound has a mute.
