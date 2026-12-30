# DeceasedCraft Armory

A single-page guide to every gun, attachment and ammo type in the TaCZ gun packs of the DeceasedCraft modpack. Data: modpack 5.11.23.

Open `index.html` in a browser. No server or install needed; the data is inlined in the page. Keep the `models` folder next to it for the 3D view; without it the page shows the icons.

## 3D view

Drag to turn, pinch or use + and - to zoom (the wheel zooms after a click on the model), Reset to go back, Show icon for the flat picture. Guns, attachments and 18 of the 24 ammo types have a model.

## Lists

- Dual wield: the button on the Guns tab keeps only the guns that can be held in pairs and shows their figures with one in each hand.
- Include dual wield: with this button on the Guns tab, guns that can be held in pairs show their figures with one in each hand.
- Star: open an item and press the star. The star button above the list shows only those, and starred guns come first when you choose a gun in the Gunsmith.
- RPM is the real pace, with the bolt or pump included. Reload is from empty to ready.

## Gunsmith

- Three builds, kept in this browser after you close the page. An empty one starts as a copy of the open build.
- Delete empties the open build; press it twice. It is hidden while there is only one build.
- Export gives the open build as a code (gun, parts, enchantments, fire mode, dual wield) to keep or send. Import reads such a code, also from the middle of a message, into the first empty build. With all three in use it replaces the open one. A code that was cut off is refused, and parts missing from this version are left out with a note.
- Suggest parts: fills the slots for one goal (all-round, DPS, recoil, aim time, hipfire, magazine, range, suppressor). It uses craftable parts unless "Show uncraftable" is on, and never changes the scope.
- When you choose a part, Sort by shows what each one does to this build.
- Materials adds up the gun and its parts.

## Shooting range

The Range tab. It uses the build that is in Gunsmith, with its attachments, fire mode and dual wield, and opens straight into the range.

Dual wield follows the TaCZ Dual Wield mod. Each hand has its own gun, rounds, reload and recoil: the left mouse button fires the left gun, the right button the right gun, and holding V aims the right gun while the left one is lowered. R reloads both guns when they hold the same number of rounds, otherwise the emptier one first. Hip spread is x1.5 (aiming x1.15), recoil x2.5 for pistols and SMGs and x2 for the double-barrels, and everything but pistols reloads in twice the time.

Two boards hang on the wall beside the lane. The left one lists the main keys. The right one sets the distance, 5 to 120 m in 15 steps: look at - or + and click, or hold to keep going; this costs no ammo and does not count as a shot. To go back to the tab you came from, press Esc twice, or the round exit button on phones.

When the page is opened from a web site, a bar shows how much is still to download (about 1.2 MB the first time, about 0.25 MB for each new gun). If the download stops, use Try again.

| Key | Action |
|---|---|
| Mouse | Look, left fires or presses a sign, right aims |
| W A S D | Move, Shift sneak, Space jump, C prone |
| Q, or W twice | Run until you stop going forward |
| R, G | Reload, fire mode |
| N | Inspect the gun (the modpack's own key) |
| Wheel | Move the dummy; change zoom while aiming (or V) |
| T, M | Reset the count, sound on or off |
| Esc | Free the mouse, again to go back |

The range is built from square blocks: a covered stand, a gravel lane with a white line every 10 blocks (yellow at 50 and 100), concrete walls and a sandbag backstop at 125 blocks. 1 m is 1 block.

An oak fence closes the doorway of the stand. Every distance, on the board and on the signs, counts from 0 m right up against it. You start 6 m behind it, where both boards are in view, so "Distance" in the figures, which is your real distance to the dummy, first reads 6 m more. The fence is one block high for walking, so a jump clears it; in Minecraft a fence counts as one and a half. Bullets pass through it, as TaCZ sets for fences.

Running is 5.6 m/s against 4.3 m/s walking. Aiming, reloading and firing hold it back, and the gun fires only after its own sprint delay. Ctrl, the run key of the game, is not used because Ctrl and W together close a browser tab. Ten guns of `bf1` have no running clip.
Bullets stop at blocks and leave a hole. The white steel targets are the target block of TaCZ: they fall when hit and stand up after 5 seconds. Only hits on the dummy count in the figures. The dummy wears no armor.

Inspect plays the gun's own clip from its pack, with separate clips for an empty gun and larger magazines where the pack has them. Firing, aiming or reloading stops it. Seven guns have none: EF46, handgun, lunge mine, M2-2 and Wex of `bf1`, BQ01 and T70TH of `rebel`.

On phones the range is played sideways. Android browsers go full screen and turn by themselves; Safari on iPhone does not allow that, so it asks to turn the phone. The boards work with the crosshair: shoot - or +. The ring on the left walks, pushed forward past its edge it runs. The round buttons on the right are pictures, and the Controls board says what each one does. Hold the trigger and drag to turn the gun while it fires. With a gun in each hand the one trigger fires both; aiming lowers the left gun and fires the right one alone.

Damage, fire rate, burst rhythm, spread, recoil, reload times and animations come from the TaCZ gun packs of the modpack; the wobble and the damage numbers of the dummy follow the dummy mod of the modpack.

The blocks, the sandbag dummy, the arms, the lettering, the footsteps, impacts and explosions are drawn and computed for this page. Nothing in `range` is taken from Minecraft. The gun sounds are the ones in the gun packs, under the same license as the rest of each pack.

## Damage and DPS

- Damage follows the gun's distance table, as in the game: the first step replaces the plain figure in the gun file, and parts that add effective range lengthen only that first step.
- DPS follows the gun's real pace: bolt, pump and lever guns add the time to work the action, burst mode uses the burst timing. The lists use the first fire mode of the gun. Explosions are left out.
- Reload time follows each gun: magazine size, clips, or rounds loaded one by one.

## Files

| File | Purpose |
|---|---|
| `index.html` | The built page |
| `models/` | 3D models, loaded one at a time when an item is opened |
| `range/` | Guns, sounds and pictures of the shooting range, loaded one gun at a time |
| `template.html` | Page source with a `__DATA__` placeholder |
| `tacz.json` | Extracted data (guns, attachments, ammo, icons, pack version, enchantments) |
| `data.json` | City Item Guide data used here, with ingredient icons |

Three ingredient icons in `data.json` come from other projects: fire charge from PrismarineJS/minecraft-assets, jerrycan from Immersive Engineering, gunpowder pinch from Create Big Cannons (CC BY-NC-SA 4.0).

## Credits

Made by naizu0209. This is a free, unofficial fan tool. Data comes from the DeceasedCraft modpack, its TaCZ gun packs and the DeceasedCraft City Item Guide.

The models, textures and icons of guns, attachments and ammo belong to the authors below. Each pack states the license [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/): share with credit, no commercial use, no altered versions. Here the models are only converted and compressed for the web; their design is unchanged.

| Pack | Authors |
|---|---|
| [TaCZ default pack](https://tacwiki.mcma.club/zh/) | TACZ Dev Team |
| [BF1 (Apocalypse)](https://space.bilibili.com/5041875/dynamic) | Amethy, Rebel-D, Hidocmatn and others |
| Suffuse | Suffuse GunSmoke Dev Team |
| Rebel Gun Pack | DianDaoFish |
| [GZ (The Division Park)](https://tacwiki.mcma.club/zh/) | youde79 |
| [Gucci Attachments](https://space.bilibili.com/407541278) | Koei |

The shooting range also uses the animations of these packs, their sounds, and the muzzle flashes, crosshair and steel target of TaCZ and its packs.

If you are one of the authors and want something changed or removed, please open an issue.
