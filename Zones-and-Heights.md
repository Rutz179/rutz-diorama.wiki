# Zones & heights

Every cell of the map has a **zone**, and each zone a height. The view is built from them; Foundry walls stand on top as wall slabs.

## Building it
- The first time a scene opens, the zones come from the scene's walls and the map colours (rooms, outside, water).
- **Auto setup** in the zone editor does it again. What was painted on this map is replaced (Ctrl+Z undoes it).
- The list beside **Auto setup** sets what the dark areas outside the rooms become: **Rock** (the Rock zone's height), **Rough** (uneven ground, different every time), **Floor** or **Void**. Hover either one for a moment to see what it does.
- If the map image can't be read (some hosts block it), colour tools are unavailable; painting still works.

## The zone editor (GM)
Open it with **Edit zones** in the panel; **Done** closes it.
- **Zones**: Void, Water, Floor, H1.5, H2, H3, H4 (named by their height), Stairs, **Wall** (its sides take the scene's wall look), **Rock** (fills the outside of the map), C3. (Wall and Rock were named C1 and C2 before.) **+** adds a layer of your own: name, colour and height. **Height per cell** lets each cell keep its own height (stairs). Remove a layer and its cells become floor.
- **Foundation** (next to the layer's name and colour): walls on or along this layer stand on it — a deck, a house's floor, a terrace. A small bar marks foundation layers. Void and Water can't be one. See [Walls & doors](Walls-and-Doors).
- **Brush**: drag to paint, Shift+drag for a rectangle. **Size** (1–5) paints a square that many cells across. **Paint height** picks the height a per-cell layer paints.
- **Magic wand**: click a colour to select similar colours nearby (Shift: on the whole map); **Range** (shown with the wand) sets how similar.
- **Half**: click near a corner of a square and that triangle takes the selected layer's height; near an edge, that half does. Click again: whole again. With the tool on, the height slider (**Half**) sets the cut part's height (at first the selected layer's); **Auto**: the next squares' height. The wheel works too. **Split along diagonal walls** cuts every square a diagonal Foundry wall runs through.
- Painting a half square with the brush or the wand makes it whole again.
- **Alt+click**: eyedropper. It shows what it picked (layer · height). On the cut part of a half square it picks that part's height into the **Half** tool.
- **Scale**: this scene's block height (20–150 %). **↺**: back to the setting.
- **Undo** (Ctrl+Z, the last 20 steps, also after saving), **Clear all**.
- Hover a button for a moment to see what it does.

## Heights in feet
- *Feet per level*: how many feet one height step is (floor = 0 ft).
- *Block scale (default, %)*: 100% is to scale (a 5 ft rise is as tall as a 5 ft square is wide). Lower it if things look too tall. A scene with its own **Scale** keeps that.
- *Highest paintable height*.
- *Wall height (ft)*: how tall Foundry walls are, from their foundation or the scene floor. 0: sized to a medium token.

## Elevation
- *Block height in token elevation* (off by default): on, a token standing on a raised block gets the block's height as its elevation, on the 2D map too (distances, flying and such count it). Off: blocks lift figures only in the Tactics View, and the 2D map keeps Foundry's elevations. Switching converts the tokens already placed.
- *Tokens on half squares*: the higher or the lower half of a square cut in two.
- Shift+Q / Shift+E raise or lower the selected token by 5 ft (flyers, climbers).

## Levels (Foundry V14)
- Each level of a scene has its own zones. The view shows the level Foundry is showing, with its walls, lights and tokens.
- A level without a map picture of its own shows the one below it, with the level's foreground drawn over it, as Foundry does.
- Heights count from the level's floor: a token standing on the second floor's floor is at ground level there. Switching *Block height in token elevation* never puts a token under its level's floor, and Shift+Q stops at it.

Next: [Walls & doors](Walls-and-Doors)
