# Maps, floors & weather

## Preset maps (GM)
A preset map is one file that holds a whole scene, ready to use: its picture, walls, lights, zones, tiles and props.
- **Bring one in**: the **Preset maps** button at the top of the Scenes sidebar opens a gallery. It shows the maps of installed map packs and of the folders you add with **Choose a folder** (a folder inside Foundry's Data, for example a map module's `maps` folder), each as a card with its picture. Pick a card and press **Make the scene**, or double-click it. **From a file** takes a single `.json` file from your computer.
- **Save one**: right-click a scene in the sidebar → **Save as a preset map**. You get `<name>.json` and a small picture `<name>.webp`. Keep the two together in a folder to share them.
- Pictures, videos and models that come from a module stay in that module: the map lists the modules it needs and tells you when one is off. Files of your own world are packed into the map file. Tokens, notes, sounds and templates are left out.
- A module can carry maps: a folder of map files, named in its `module.json` under `flags.rutz-diorama.maps`. Its maps then show in the gallery by themselves.

## Floors on regions (GM)
In the region tools (the **Regions** button in the panel), the **Floor** row lays a repeating floor over a region's whole shape.
- **No floor**, eight samples (Wood planks, Dark planks, Flagstone, Cobblestone, Brick, Tile, Dirt, Carpet) or **Pick a picture** for a picture of your own.
- ↻ turns the pattern 90°; − and + make it smaller or larger.
- With a region picked, the row changes that region. With none picked, it sets the floor of the next region you draw.
- The floor shows in the Tactics View only (the 2D map keeps the region's colour). The pattern lines up with the grid, so neighbouring regions join.

## Weather on the ground
*Weather* draws the scene's weather and FXMaster effects in 3D. With *Weather on the ground* on, snow settles on the ground, on props and on bridges, and rain wets them and dims the light. A region marked **Indoors** keeps the weather out.
- *Snow cover* sets how deep the snow gets (at 100%, snow lies light and a blizzard deep). *Lightning flashes*: faint flashes now and then in storms.
- **With Rutz's Days**: the view follows today's weather from Days (drizzle, rain, downpour, thunderstorm, snow, blizzard). With *Ground follows game time* on, snow builds up while it falls and melts by the hour after it stops (faster in warm weather, not at all in the cold), and rain dries in about 8 hours of game time.

## Backdrop
*Backdrop colour* sets what is behind the board: **Blue-grey (default)**, **Dark grey**, **Black** or **Custom (two colours below)**; *Dim the backdrop* darkens it. Scene configuration → **Tactics View backdrop** puts a picture or a video (webm, mp4) behind one scene, as **Fill** or **Show all**.

## Lock rotation
Scene configuration → **Lock rotation**: Holds the direction you look from now. No Q / E or free turning here. To change the direction, untick it, turn the view and tick it again.

Next: [Director (add-on)](Director)
