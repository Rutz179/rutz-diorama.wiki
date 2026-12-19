# Effects & tiles

## Spell effects
*Show spell effects*: Sequencer effects (JB2A and others) show in 3D — standing up, lying flat, or flying as beams. *Effect lighting*: they light their surroundings in their own colour. *Standing effect size* scales the standing ones.
- Effects attached to a token (Sequencer's `attachTo`) stand up with its standee.
- *Fit effects to their squares*: lasting effects on a template or region (a web, a cloud) and effects placed from the panel cover exactly their squares and follow the block heights, instead of standing as a big box.
- How they look, unless you pick: webs, vines, grease, caltrops, blood lie **Flat**; fog, clouds, smoke, darkness and fire rise as a **Volume** (up to the region's top, else *Volume effect height (squares)*); ice and the rest are **Layered** (thin layers, *Layered effect height (squares)*). Art that gives no light of its own takes the light of the ground under it.
- **Open effect groups…** (settings, Effects tab): drag effects into **Lie flat**, **Stand up**, **Fog & clouds (volume)** or **Vines & webs (volume)**. The rest is decided automatically.
- *Volumetric fog and plants*: fog stacks high, vines and webs low, in layers or a translucent box (shape, height, layers, opacity per group).

## Ground effects (GM)
The **Effects** button in the panel (it needs Sequencer and JB2A effects; without Sequencer the button says so):
- **My effects (most used first)** and a search over your installed JB2A packs; **+** adds an effect to your list (name it).
- Pick **Size**, **Squares** or **Region**, the **Look** (auto, **Flat**, **Layered**, **Volume**), **Stays** or **Once**, and **Glows** or **No light**, then click the ground to place it. With **Region**, a click fills the whole region under it (size: squares per repeat of the picture).
- **Placed effects** (also ones other modules placed): ☀ / ☾ turns an effect's light on the blocks off or on (with *Effect lighting* on); the look button sets that effect's look (auto, Flat, Layered, Volume, Standing). **End** one or **End all**.
- Ctrl+Z undoes the last placing, filling, ending, look or light change.
- **Find & edit effects…** opens a browser to look through effects and edit your list.

## Water (Ionrift Waterline)
With Ionrift Waterline on, *Waterline water* (Performance tab) draws its water regions on the floor as moving water, in each region's colour, opacity and kind (river flow, lake ripples, coast waves and foam). Figures in the water get rings around them; raised blocks stay dry. *Water ripples (%)* (0–100, default 50) sets how strong those rings are, for each player on their own.

## Tiles
- *Ground tiles*: tiles below the roof height (rugs, props, decals) and Splatter blood are drawn on the floor.
- *Roof tiles*: overhead tiles over rooms. **Show, fade over my tokens** follows each tile's occlusion setting in Foundry; **Hide** leaves them out. Figures under a roof are hidden until it fades.
- Each roof is drawn at its tile's elevation (on V14, counted from the floor of the level on view), so a roof set to 50 ft floats higher than one at 20 ft.
- A tile's tint and picture scale (its Appearance tab) show in 3D too.
- Foundry's tile settings have a **Tactics View** row: where the tile shows (**2D only**, **3D only**, **Both**) and how (**Flat on the floor**, **Standing up**, **Standing up as a fixed board** or **Auto (floor or roof by elevation)**). **Centred**: the picture stands over the middle of its square (isometric art). **Ignore terrain height**: the tile stands on the scene floor plus its elevation. **Board angle**: a board can face any way.
- The same row also has **3D model (.glb)** and **Bridge / deck**: see [Props & 3D models](Props-and-3D-Models).
- Scene configuration → **Tiles**: **Per tile · unset tiles in 2D and 3D (default)**, **Per tile · unset tiles in 2D only** or **No tiles in 3D (background only)**. Tiles dropped in 3D show in 3D only; *Ask when placing a tile in 2D* asks for one placed on the 2D map.

## Working on tiles in the view (GM)
With the Tactics View open, pick Foundry's tile controls: click a tile to pick it (Shift: more), drag to move, drag a corner to size, Ctrl+Q/E to turn 90°, Shift+wheel to turn a board 15° (Alt: 1°), Shift+Q/E for its height, Delete to remove. Double-click opens Foundry's tile settings; right-click gives **Hide** / **Show**, **Lock** / **Unlock**, **Tile way…** (floor, stand, board or auto, with **Any angle**) and **Tile settings…**. A tile set to a 3D model is picked by clicking the model itself, and has a round dot on top for its height ([Props & 3D models](Props-and-3D-Models)).

## Drawings
- Foundry drawings show in 3D (the drawing's settings, **Tactics View**: **Floor**, **Stand** or **Board**). Pattern fills show on the 3D floor too.
- With the drawing controls picked, a drawing tool draws on the ground in the view; the select tool picks drawings (Shift: more) to move, size, turn (Ctrl+Q/E), raise (Shift+Q/E) or delete.

## Map notes
*Map notes*: journal pins stand as small signs while Foundry shows notes. Hover one for its name; double-click opens its journal; the GM right-clicks it for the note's settings.

## Token effects (Token Magic FX)
*Mirror TMFX effects* draws some Token Magic FX filters on the figures in the view: fire, glow, outline, electric, shockwave, distortion, and a filter's tint and transparency. A token's own tint and mirroring show too. *Token effect quality* (**Off**, **Low**, **High**) is each player's own, for slower computers.

## More
Models, bridges and the Props drawer: [Props & 3D models](Props-and-3D-Models). Preset maps, floors on regions and weather on the ground: [Maps, floors & weather](Maps-Floors-and-Weather).

Next: [Props & 3D models](Props-and-3D-Models)
