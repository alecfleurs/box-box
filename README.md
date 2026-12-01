# Box Box

An original C64-style Formula racer in the spirit of the 1980s pit stop classics. Race seven rivals on four circuits, manage tire wear and fuel, and pick your moment to box. Installable Android PWA, landscape, thumb controls, works offline.

Play: https://alecfleurs.github.io/box-box/

## Features
- Pseudo-3D road with hills, strict C64 16-colour palette, original pixel art, font and sound made in code
- Four original circuits: Valmonte, Hartwick Park, Costa Bravura, Nordfjell Ring
- Single race or a four-race season (points 9, 6, 4, 3, 2, 1)
- 3, 6 or 10 laps; Easy, Normal and Hard
- Tire wear per corner shown by tire colour (grey, yellow, orange, red, flashing); worn tires blow out
- Fuel for about three laps; pit lane on the right before the start line
- Pit stop mini-game: tap tires to change them, tap FUEL to refuel, tap GO
- Best lap record per track and level

## Controls
- Left thumb: drag to steer
- Right thumb: GAS and BRAKE
- Keyboard: arrows (Up gas, Down brake), P pause, M mute; in the pit 1-4 tires, F fuel, Enter go

## Files
`index.html` (game), `sw.js` (offline cache), `manifest.webmanifest`, icons. No dependencies.

Releasing: bump `APP_VERSION` / `APP_DATE` in `index.html` and `CACHE` in `sw.js`.

## Authors
Idea by Aleksandar Cvetković. Built together by him and Claude (Anthropic).
