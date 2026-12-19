# Walls & doors

## Wall looks (GM)
The **Walls** button in the panel opens the wall tab. Pick **Walls** or **Doors** at the top.
- **Whole scene**: what you set goes on every wall of this scene. Walls with a look of their own keep it (a short note says how many). **Per wall**: click a wall to give it what you set; Shift+click takes that wall's settings to change and give back; Alt+click: back to the scene's. **Clear per-wall looks** removes them.
- After you click a wall (or Shift+click it), changing the colour, look or pattern changes that wall too, until you click another wall, Alt+click, switch tabs or close the wall tab. Ctrl+Z undoes it step by step.
- Looks: **From the map** (the wall art under the wall, stacked up its face), **Brick**, **Stone**, **Plaster**, **Lattice** (see-through bars), or one of **My pictures**. The colour box tints them, **Pattern** scales the pattern (for the lattice: the spacing of the bars).
- **Hidden** (in **Per wall** only): the wall still blocks sight but isn't drawn. While you give walls their looks, hidden walls show as a light-blue line.
- **My pictures**: **Add a picture** from your files (e.g. a wall texture pack). Battle-map wall strips on a transparent sheet are cut out and stacked up the wall. Pictures with gaps (fences, grates) can be seen through, and their shadows have the same gaps.
- Hover a button for a moment to see what it does.

## Where walls stand
- A wall stands on the highest **Foundation** layer it touches (either side, anywhere along it), else on the scene floor. Mark raised floors as **Foundation** in the zone editor ([Zones & heights](Zones-and-Heights)).
- One top per wall: its foundation plus its height. Parts over lower ground reach down to it.
- Other blocks (rocks, stairs, half blocks, crates) never lift a wall. Where they are taller than it, they only hide it.
- A wall touching two foundations of different heights stands on the higher one. Split the Foundry wall to change that.
- A door stands on its foundation (or the scene floor); the gap under it is filled with wall.
- On a scene without foundations every wall stands on the scene floor, so a wall on raised ground needs that layer marked **Foundation**.

## Wall height and windows
- **Height** (ft): how tall the wall is, from its base. Empty: the *Wall height (ft)* setting. A wall given only a height (a 3 ft railing) still stands on its foundation.
- **Base** (ft above the floor): where the wall starts. Empty: automatic (its foundation, else the floor). 0: the floor, whatever is beside it. A wall given its own base keeps it.
- **Window**: **Low**, **Middle** or **High** in its wall; windows move with the wall's base and height. **Glass**: **Blue**, **Clear** or **Open**.
- Each box takes a typed number, the slider or the mouse wheel (Shift: ten steps at a time).
- The Wall Height module's bottom and top are used when a wall has them.

## Door looks
Same tab, **Doors**: **Planks**, **Solid colour** or **My pictures (fitted to the door)** — the picture is stretched over the whole leaf (double doors get half each). **Per door** works like per wall.
- **Opening**: **Default**, **Sink**, **Rise**, **Slide** or **Swing**, for the whole scene or **Per door**. Which one counts: the door's own, then Foundry's door animation (wall settings), then the whole scene's, then the *How doors open* setting.
- Hover the **Doors** button for a moment for how doors in the view are used.

## Opening doors
- Click a door to open or close it; the GM right-clicks a closed door to lock or unlock it (an open door stays as it is, as in Foundry). *Door markers* mark doors near your tokens: **Subtle (glowing outline)**, **Clear (white badge)** or **Off**; *Door marker range (squares)*. Markers show where the door stands, even while the walls around it are lowered, and only for doors in sight.
- With **Clear (white badge)**, a door showing its badge opens only by clicking the badge, so a click meant for a figure can't open it.
- *Door markers in combat* (on by default): in combat the markers rise above the doors (higher where a figure or its bars would be under them) and only they open the doors, whatever the marker style.
- Locked doors are marked in red, with a padlock.
- The GM sees every door's outline faintly, near a token or not (the padlock only when zoomed in close).
- GM, pointer over a door: **F** makes it open the other way (swing in or out, slide left or right), **Shift+F** flips its picture, **H** moves its hinge to the other end. All stay with the wall.
- *How doors open*: sink into the floor, rise into the lintel, slide into the wall or swing open — for doors with no **Opening** of their own and no Foundry door animation.
- Secret doors look like plain walls to players until they are opened.

## Lowered walls
*Lower what is in front* (also a panel button): off, walls only, or walls and tall blocks. Walls between the camera and the middle of the view lower to a low stub so you can see into rooms.
- Walls right in front of your selected tokens (else your own) lower too, wherever the token is on the screen. *Lowered wall width*: how many squares to each side of your token (1–6).
- *Closed doors stay up*: closed doors keep standing while the walls around them lower, so you can still tell a door is there. Open doors lower with the walls. The wall over a door (open or closed) lowers too, and vanishes at the top of the doorway instead of coming down.
- A wall whose far side your tokens can't see stays up: lowering it would only show darkness, and would give away rooms the players haven't found. Double walls (two wall lines side by side) still lower together, for players too.

## Kinds of Foundry walls
| Foundry wall | In the Tactics View |
|---|---|
| Normal | Wall slab |
| Terrain (limited sight) | Setting *Terrain walls*: **Drawn as walls**, **Not drawn (still count)** or **Lattice (see-through)**. A terrain wall given its own look in **Per wall** shows that look; Alt+click gives it the scene's look (paint **Lattice** on it, or **Clear per-wall looks**, to get the lattice back) |
| Window (sight by proximity or distance) | Sill and a pane of glass |
| Invisible (doesn't block sight) | Not drawn; still blocks movement |
| Ethereal (doesn't block movement) | Drawn as a plain wall, so it gives nothing away; tokens pass through (setting *Ethereal walls*) |
| Along the scene's outer edge | Hidden by default, still blocks (setting *Walls on the map's edge*) |

Next: [Light & sight](Light-and-Sight)
