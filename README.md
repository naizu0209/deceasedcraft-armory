# DeceasedCraft Armory

A single-page guide to every gun, attachment and ammo type in the TaCZ gun packs of the DeceasedCraft modpack. Data: modpack 5.11.23.

Open `index.html` in a browser. No server or install needed; the data is inlined in the page.

## Lists

- Star: open an item and press the star. The star button above the list shows only those, and starred guns come first when you choose a gun in the Gunsmith.
- RPM is the real pace, with the bolt or pump included. Reload is from empty to ready.

## Gunsmith

- Three builds, kept in this browser after you close the page. An empty one starts as a copy of the open build.
- Delete empties the open build; press it twice. It is hidden while there is only one build.
- Export gives the open build as a code (gun, parts, enchantments, fire mode, dual wield) to keep or send. Import reads such a code, also from the middle of a message, into the first empty build. With all three in use it replaces the open one. A code that was cut off is refused, and parts missing from this version are left out with a note.
- Suggest parts: fills the slots for one goal (all-round, DPS, recoil, aim time, hipfire, magazine, range, suppressor). It uses craftable parts unless "Include uncraftable" is on, and never changes the scope.
- When you choose a part, Sort by shows what each one does to this build.
- Materials adds up the gun and its parts.

## Damage and DPS

- Damage follows the gun's distance table, as in the game: the first step replaces the plain figure in the gun file, and parts that add effective range lengthen only that first step.
- DPS follows the gun's real pace: bolt, pump and lever guns add the time to work the action, burst mode uses the burst timing. The lists use the first fire mode of the gun. Explosions are left out.
- Reload time follows each gun: magazine size, clips, or rounds loaded one by one.

## Files

| File | Purpose |
|---|---|
| `index.html` | The built page |
| `template.html` | Page source with a `__DATA__` placeholder |
| `tacz.json` | Extracted data (guns, attachments, ammo, icons, pack version, enchantments) |
| `data.json` | City Item Guide data used here, with ingredient icons |

Three ingredient icons in `data.json` come from other projects: fire charge from PrismarineJS/minecraft-assets, jerrycan from Immersive Engineering, gunpowder pinch from Create Big Cannons (CC BY-NC-SA 4.0).

## Credits

Data and icons come from the DeceasedCraft modpack, its TaCZ gun packs and the DeceasedCraft City Item Guide. Made by naizu0209. This is an unofficial fan tool.
