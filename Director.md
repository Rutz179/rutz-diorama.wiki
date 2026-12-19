# Director (add-on)

**Rutz's Tactics View: Director** is a free add-on that plays short cinematics in the Tactics View: camera moves, banners, slow motion, impact frames, and bubbles over a figure's head. Made by 看透心灵之眼 and 玉米, free to share; maintained by Rutz.

## Install
Foundry setup → **Add-on Modules** → **Install Module** → paste this manifest URL:
```
https://github.com/Rutz179/rutz-director/releases/latest/download/module.json
```
It needs Rutz's Tactics View 2.7.0 or later. Installing by hand? The folder must be named `rutz-director`. The interface follows Foundry's language (English, Korean, Japanese, Simplified Chinese).

## Opening it
The clapperboard in the token controls, or the same icon on the Tactics View panel. Select or target a token first: the cinematic plays on it. The window has four tabs: **Cinematics**, **Emotes & Loot**, **Auto** and **Settings**. A− and A+ change its text size.

## Cinematics (GM)
Nineteen cinematics, each a card with a picture:
- **Featured & Loot**: Boss Entrance, Item Get!, Hero Orbit, Summon Rise
- **Combat & Fantasy FX**: Heavy Strike, Dragon Roar, Timestop Slash, Shadow Blink, Holy Ascension, Cataclysm Storm
- **Impact & Camera Feel**: Impact Frame, Hit Stop, Speed Ramp, Slow-mo Dodge, Focus Pull
- **Tours & Comedy**: Scene Flyover, Party Roll-Call, Duel Cutaway, Comic Fall

Under the cards:
- **Sync all players**: everyone sees it. **Take over camera**: off, the others keep their own camera and see only the moves, banners and bubbles. **Restore camera** puts the camera back afterwards. **Auto-open player view** opens the view for players who are on the 2D map.
- **Banner text**: your own title and subtitle for the banner. **Framing Adjustments**: Zoom Scale, Pitch Offset, Letterbox.
- **Link Rideable mount**: with the Rideable module, a mount and its rider move together.
- **Stop & Reset Camera** ends a cinematic. **Copy Last Macro** puts the last one on the clipboard as a macro.

## Bubbles and item reveals
- **Bubbles**: eight of them (Alert, Huh?, Angry, Love, Gloom, Sparkle, Sleepy, Shock), with a line of text or a picture if you like. The camera stays where it is.
- **Emote wheel**: hold **B**, move toward a bubble and release. Change the key in Foundry's Configure Controls.
- **Players**: with *Allow players to send emote bubbles* on, players get the bubbles for their own tokens.
- **Item reveal**: pick an item from the selected character's inventory, or type a name and an icon. Its quality sets the colour.

## Auto
On the **Auto** tab, with **Cinematic Stage** (crit cut-ins) turned on: **On a natural 20** and **When hit by a critical** play one of the cinematics you tick, at the chance you set. Only while the Tactics View is open · not for secret rolls · 12 s rest after one.

## Settings
*Allow players to send emote bubbles*, *Auto-open Tactics View on synced cue*, *Restore camera after cutscene by default*.

## Macros (`game.rutzDirector`)
```js
await game.rutzDirector.playPreset("timestop-slash", { sync: true, restoreCamera: true });
await game.rutzDirector.emote("alert", { text: "Ambush!", sync: true });
await game.rutzDirector.lootReveal({ name: "Sunblade", img: "icons/weapons/swords/sword-gold-holy.webp", rarity: "legendary", sync: true });
game.rutzDirector.stop({ sync: true, restoreCamera: true });
```

Next: [Settings](Settings)
