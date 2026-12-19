# Props & 3D models

A tile can be a real 3D model in the view: furniture, trees, rocks, bridges. Pick ready-made ones from the drawer of the free add-on **Rutz's Tactics View: Props Lite**, or bring your own `.glb` file. On the 2D map such a tile shows its picture; in the view it shows the model, lit and shadowed with the scene.

## Your own 3D model (.glb)
1. On the Tiles layer, make a tile. Any picture will do (it is what the 2D map shows).
2. At the bottom of the tile's settings, set the Tactics View row to '3D model (.glb)' and choose the model file.
3. In the Tactics View, click the model to pick it. Drag a corner to resize (Shift: freely), a round dot on a side stretches that side only, the round dot on top sets its height, Ctrl+Q/E turns it.

- The model is fitted to the tile's box and keeps its proportions, so there is no need to type pixel sizes until it looks right. **Shift**+drag a corner sizes it freely. To make it longer or wider on one side only, drag the **round dot in the middle of that side**: the other side and its height stay as they are.
- Draco or Meshopt compressed files, and KTX2 textures, cannot be shown. Export the model without compression.
- *3D models* (settings, **Tiles & props**): **On (with shadows)**, **On, no shadows (lighter)** or **Off (flat pictures)**.
- The same steps are in the settings window, on its **Help** page ([Settings](Settings)).

## Working on a model in the view (GM)
With the view open, pick Foundry's tile controls.
- Click the model itself to pick it (its body, not only the floor under it); drag to move it.
- A frame shows around the picked model: drag a **corner** to size it, a **round dot on a side** to stretch that side only, the **round dot on top** to set its height. Double-click the model itself to open its settings.
- Ctrl+Q/E turns it 90°, Shift+wheel 15° (Alt: 1°); Shift+Q/E raises or lowers it; Delete removes it.
- Double-click opens its window; right-click gives **Hide**, **Lock**, **Tile way…** and **Tile settings…**.

## Bridges and decks
In a tile's settings (the **Tactics View** row) or its **Tile way…** window, choose **Bridge / deck**. A thin board, top at the tile's elevation. Tokens walking on from near that height rise onto it; lower ones go under.
- *Bridges carry tokens* (on by default): the token's elevation becomes the bridge's height when it walks on, and the floor's again when it walks off. Flying tokens and elevations you set by hand are left alone.
- Snow settles on a bridge and rain wets it, like the ground ([Maps, floors & weather](Maps-Floors-and-Weather)).

## The Props add-on
**Rutz's Tactics View: Props Lite** is a free add-on: a drawer of ready-made furniture, plants, trees, rocks and a bridge (models by [Quaternius](https://quaternius.com), CC0), sorted by room and use.
- **Install**: Foundry setup → **Add-on Modules** → **Install Module** → paste `https://github.com/Rutz179/rutz-tactics-props/releases/latest/download/module.json`, then turn it on in your world.
- **Open** (GM): the sofa button on the view's panel, or the sofa tool in Foundry's tile controls.
- **Pick and place**: choose a category on the left and click a picture, then click the map or the view. Keep clicking to place more; Esc or right-click stops. A stack mark on a picture means it has several designs (**F**: the next one).
- **While placing**: Ctrl+Q/E or Shift+wheel turns it, Shift+Q/E changes its height, Alt places it off the grid, [ and ] tip it.
- **Change it**: double-click a placed prop for its own window: design, colours, direction, tilt, height and size.
- Bridge props can be walked on, like a **Bridge / deck** tile.
- **How-to**: the first time you open the drawer a short guide shows. The **?** button on the drawer shows it again, and so does the **Help** page of the Tactics View settings.

Next: [Maps, floors & weather](Maps-Floors-and-Weather)
