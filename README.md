# otPokemon Sprites

Sprite assets from otPokemon (otponline.com - Tibia-based Pokemon MMO), exported from the client's `.spr` into individual PNGs.

Most files are sheets, not single frames. Dimensions are multiples of the 32×32 base tile, so animation sits inside the same image. A 256×192 outfit sheet is an 8×6 grid of 32×32 cells, and effects are tall strips of stacked frames.

| Folder | Files | Size | Common size |
|---|---|---|---|
| itens | 39,169 | 87 MB | 32×32 |
| effects | 1,715 | 59 MB | 32×192 |
| outfits | 7,055 | 146 MB | 256×192 |
| missiles | 160 | 0.8 MB | 96×96 |

889 items, 344 outfits, 71 effects and 1 missile were empty and were not included.

Names carry the sprite id from the `.dat`, zero-padded, so they sort the way you'd expect: `item_00100.png`, `outfit_7000.png`, `effect_1000.png`, `missile_001.png`.

Folders on GitHub cap at 1,000 files, split by id range (`itens/00000-00999/`, `effects/1000-1999/`). `missiles` stays flat at 160.

The PNGs are bare: `IHDR`, `IDAT`, `IEND` and nothing else.

Pokemon and all related names, characters, and assets are trademarks and copyrights of Nintendo, Creatures Inc., GAME FREAK inc., and The Pokemon Company. Engine assets derived from Tibia are property of CipSoft GmbH.
