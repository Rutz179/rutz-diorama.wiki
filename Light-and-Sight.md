# Light & sight

## Scene lights
With *Use scene lights* on, Foundry's lights (ambient lights, token lights) light the blocks, clipped by walls as on the 2D canvas.
- Bright light shows the map as painted, dim light about half; the light's **luminosity** sets its strength. In daylight, white light adds nothing (as in Foundry) while coloured light still tints what it reaches.
- *Light falloff*: bright and dim light told apart (**Distinct**), or **One soft falloff**.
- A light standing on a raised block lights that block; the ground far below gets less.
- Lights that are off in 2D (or outside their darkness range) are off here too.

## Placing lights (GM)
With the Tactics View open, pick Foundry's lighting controls: a small bar appears in the view.
- **Place** (on): a click places a light; it turns off after one, Ctrl+click keeps placing. Drag while placing to set its size.
- Sizes **Candle**, **Torch**, **Lantern**, **Large** (hover one for its bright / dim feet), **Light colour** and **Height**. A change goes to the picked lights too.
- Drag a light's dot to move it, double-click for its settings, right-click to turn it on or off, Shift+Q/E for its height.

## Light animations
*Light animation*: **Glow and animation**, **Glow only** or **Off**. Every core Foundry animation is drawn as a pattern around the light, with its **speed**, **intensity** and **reverse direction**: torch, flickering light, pulse, sound-reactive pulse, star light, chroma, fairy light, rainbow swirl, radial rainbow, energy field, pulsing wave, bewitching wave, swirling fog, smoke patch, ghostly light, vortex, mysterious emanation, sunburst, light dome, hexa dome, force grid, revolving light and siren. Only the animated light's own part changes, so lights overlapping it stay as they are.

## Light & fog (GM)
The ☀ button in the panel, **Light & fog**, sets this scene for everyone:
- **Scene light** (how bright the scene's own light is — a map painted dark wants less) and **Token brightness**. **Default** puts both back.
- **Fog of war**: **Off**, **Hide**, **Explored** or **Dim** (see below). **Reset fog** clears where everyone has explored on this scene.

## Darkvision and other sight modes
- A token sees the way its Foundry sight mode says: darkvision shows unlit places in grey and brighter, as on the 2D canvas (PF2e's darkvision too); places a real light reaches keep their colour, and in daylight everything shows in colour.
- *Darkvision: brightness (%)* (GM, Sight tab): 100–300, default 150. Higher looks more like daylight (shading and shadows stay, still grey); 300 is like daylight.

## Fog of war
*Outside of sight (fog of war)* — how places your tokens can't see look, room interiors included:
- **Hide**: hidden; tokens, effects, regions and templates there are hidden too. Places never seen show nothing at all, not even their block heights, walls or shadows.
- **Dim where explored** (default): places already seen stay grey, the rest is hidden as with **Hide**. It needs Foundry's fog exploration on in the scene's settings.
- **Dim**: everything out of sight shows grey.
- **Off (no fog)**: everything shows.

A scene with its own **Fog of war** (**Light & fog** button) uses that instead.

## GM sight
- The eye button in the panel, or **Ctrl+G**: **GM sight: everything** or **GM sight: the selected token's**. It follows Foundry's own GM Vision (the lighting tool): switching either one switches the other.
- *GM sight: brightness* — how much darkness lifts while GM sight is on: Medium (like Foundry's GM view), Full light, or As the scene.

## Weather
*Weather* draws FXMaster rain, snow, fog, embers and leaves over the view too.

Next: [Tokens & combat](Tokens-and-Combat)
