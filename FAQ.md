# FAQ

**It won't open on this scene.**
The Tactics View needs a square grid. Hex and gridless scenes stay 2D. Also check Scene configuration → **Start**: **Off on this scene** turns it off there.

**Players can't open it.**
The GM turns on *Allow players* (settings, **Players** tab), or sets the scene's **Start** to **Start in the Tactics View**.

**My walls dropped to the floor after 2.7.0.**
Walls now stand on **Foundation** layers. Open **Edit zones**, pick the raised layer (a deck, a house's floor) and press **Foundation**. A wall that should start somewhere else can get its own **Base** in the wall tab ([Walls & doors](Walls-and-Doors)).

**The heights are wrong after I moved walls.**
Open **Edit zones** → **Auto setup** to rebuild from the walls and colours, or paint the cells by hand. Ctrl+Z undoes.

**A token on an upper level (V14) disappeared from it.**
Its elevation is under that level's floor (older versions could do that when *Block height in token elevation* was switched). Set its elevation to the level's floor in the token HUD, or switch the setting on and off once: tokens are put back on their level's floor.

**Things look too tall.**
Lower *Block scale (default, %)* (Heights & zones), this scene's **Scale** in the zone editor, or *Wall height (ft)*.

**It's slow on my laptop.**
Turn off *Shadows*, lower *Max FPS* or *Map detail*, raise *Pixel size* (**Performance** tab). To see what costs the most, run this macro with the Tactics View open and use it as usual for a few seconds:
```js
game.modules.get("rutz-diorama").api.perf()
```

**My darkvision token still sees the dark.**
Check the token's sight mode in its token settings (Vision). The GM can make darkvision brighter with *Darkvision: brightness (%)* (Sight & light tab).

**Lights look different from 2D.**
Check the light's luminosity and colour intensity in Foundry, and **Scene light** under the ☀ **Light & fog** button for a map painted dark. In daylight white lights add nothing, as in Foundry.

**The colour tools are greyed out.**
The map image can't be read by the browser (the host doesn't allow it). Painting by hand still works.

**Can I open it from a macro?**
```js
game.modules.get("rutz-diorama").api.toggle()   // also open() / close()
game.modules.get("rutz-diorama").api.settings() // the settings window
```

**My macro changes a token's image, but the standee stays the same.**
A standee shows the actor's portrait unless you say otherwise, not the token image. Set *Standee art* to **Token image** (settings, **Standees**) and the standee follows the token's image, macros included. For a character that changes shape, the token's **Tactics** tab has **Faces (picture presets)**: up to ten pictures, switched with Alt+Shift+digit ([Tokens & combat](Tokens-and-Combat)).

**How do I use my own 3D model (.glb)?**
Make a tile, set its **Tactics View** row to **3D model (.glb)** and choose the file. Then size it in the view: corners for its size, the round dot on top for its height. See [Props & 3D models](Props-and-3D-Models).

**Where is the help?**
The **?** button on the Tactics View panel opens the **Help** page of the settings window: the keys, the steps for your own 3D model, and the guides of add-ons. The link to this wiki is at the bottom of that page.

Something else? Ask on [Discord](https://discord.gg/bB7Ca666Bv).
