# Tokens & combat

## Standees
- Tokens stand up as paper standees on round bases. *Standee art*: the actor portrait or the token image (with random wildcard token images, each token stands as its own picture). *Standee size*: at 1, a medium token is about 6 ft tall.
- *Standee outline*: none, thin or thick, in *Outline colour*. Selected and targeted figures always get one.
- **F** turns the selected figures around, **Shift+F** turns them upside down (saved on the token, everyone sees it).
- Figures behind walls show through as a silhouette: your own tokens (for the GM: the player characters), the selected and hovered ones, and the one whose turn it is.
- **Y** (top-down), or a free camera tilted nearly straight down, lays each token flat as the 2D canvas draws it (its picture, dynamic ring, size and tint): no base, a thin orange border when selected, the token's colour when hovered, blue on its turn.
- A token you only hear, or find with a special sense such as tremorsense, shows as Foundry's wave outline: no picture, name or HP bar (top-down: rings inside its circle).

## Pictures for a token
Token configuration has a **Tactics** tab:
- **Standing picture** and **Picture while selected** (or the same as standing). Pixel art about 64 px tall on a transparent background, feet at the bottom, looks best; animated gif, webp and webm work.
- **Faces (picture presets)**: more pictures of the same character (another form, an expression) in slots 2–10; 1 is the standing picture. Switch with Alt+Shift+digit on the selected tokens; change the keys in Foundry's Configure Controls.
- **Animated pictures**: always play (default), play while selected, or never. **Height** of the figure.
- **Hover (ft)**: birds, bats, fairies… show this high whatever their elevation.
- **Applies to**: **Whole character** (saved on the prototype, for its tokens in every scene: PCs) or **This token** (best for NPCs).
- The frame editor: drag to move, wheel to zoom, the blue ellipse marks the feet. **Auto** fits the visible part with the feet on the ground.
- **Facing**: pick the side the picture faces and it flips toward where it walks.

## Status icons and health
- *Status icons*: **Around the base**, **Over the head (3 + count)** (hovering or selecting shows all), **Both**, **On the figure** or **Off**.
- *Round status icons on the 2D canvas too*: round badges around tokens on the 2D map. Off: Foundry's own layout.
- *Health bars*: who sees the HP bars over heads.
- Damage and healing rise over the token as red and green numbers: only what the system applies (the chat card's damage and healing buttons, persistent damage). They show even with health bars hidden. HP typed into a sheet or the token HUD, and Elite/Weak, show nothing.

## Combat
- The token whose turn it is gets a blue ring and a soft column of light; the next one gets three yellow arcs.
- *Turn marker (2D)*: the same rings under tokens on the 2D canvas.
- Defeated tokens tip over and a dead one gets a dark red X on its base. Tokens with a status from *Statuses that lie down* tip over too, on their side or face down (at first: unconscious, asleep, prone face down).
- *Still when down*: an animated figure stops playing **When dead** (default), **When dead or lying (prone, unconscious…)**, or **Keep playing**.

## Moving
- Drag a token: the path shows the distance, the actions it costs and difficult terrain (regions with a movement cost) the way Foundry and the system count them. A wall in the way shows **Blocked by a wall**.
- Waypoints with F while dragging, or release with Ctrl for waypoint mode.
- *Count this turn's moves* (GM; off by default in PF2e and SF2e, where each move counts on its own): in combat, dragging a token again counts on from where it already went this turn (total, diagonals, colours) and shows that path. Hovering a token in combat shows where it went this turn.
- *Click to move*: **Left click** or **Right click** on an empty square moves the selected tokens; the other button deselects.
- Ghost move (GM): with Foundry's unconstrained movement tool on, moves go through walls and aren't held back by terrain. The distance shown still counts difficult terrain.
- *Distance on hover*: with one token selected, hovering another shows the distance (Daggerheart: its range band). In Daggerheart, holding **Alt** draws the Very Close, Close and Far rings around the selected tokens.

## Sheets
**I** opens the selected token's sheet (with none selected: your assigned character) on its inventory tab; **I** again closes it.

## Auras
Auras (Bless and the like) show as an outline for the token you pick. *Show NPC auras* (also a GM panel button) lets players see an NPC's aura outline when they click it.

Next: [Regions & templates](Regions-and-Templates)
