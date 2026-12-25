# Block Fighter+

An easy 3D brawler for iPad. Wobbly block fighters punch, grab and throw each other off floating arenas. The last one standing wins.

## Play
Open `index.html` in a browser. It needs an internet connection to load the 3D library (three.js) and fonts.

| | Touch | Keyboard |
|---|---|---|
| Run | Drag on the left side | WASD or arrow keys |
| Punch | Punch | J or X |
| Grab / throw | Grab, then Throw | K or C |
| Jump | Jump | Space |
| Pause | Pause button | Esc |

## Change things
Everything is in `index.html`:
- `HEROES`: the fighters' names, colors and extra blocks
- `ARENAS`: the maps, gravity, slipperiness, bounce pads, belts, spinning bars, geysers, bosses and the opponents in each round
- `POWERS`: the plus-shaped power-ups
- `ITEMS`: crates, barrels, bombs and balls to throw
- `WEAPONS`: toy weapons that lie around the levels
- `SONGS` and `MIX`: the music, and which tune each map gets
- Level size: `size` on an arena, or the default stretch just below `ARENAS`
- `COLORS`, `EYES`, `MOUTHS`, `HATS`, `ARMOR`, `BACKS`: the parts in the fighter maker

Progress is saved in the browser on each device. **Start over** on the home screen locks the won fighters and arenas again.

Raise `VERSION` in `index.html` with every change: devices showing an older version then reload themselves. The version shows in the corner of the home screen.
