# Texture sources

Every texture here is made from a surface published by [Poly Haven](https://polyhaven.com) under
[CC0](https://polyhaven.com/license): free for any use, including games that are sold, with no credit required.

| Files here | Poly Haven surface |
| --- | --- |
| cobble | [patterned_cobblestone](https://polyhaven.com/a/patterned_cobblestone) |
| slab | [large_grey_tiles](https://polyhaven.com/a/large_grey_tiles) |
| asphalt | [asphalt_04](https://polyhaven.com/a/asphalt_04) |
| gravel | [gravel_floor_02](https://polyhaven.com/a/gravel_floor_02) |
| roof | [clay_roof_tiles_02](https://polyhaven.com/a/clay_roof_tiles_02) |
| plaster | [red_plaster_weathered](https://polyhaven.com/a/red_plaster_weathered) |
| peel | [rough_plaster_broken](https://polyhaven.com/a/rough_plaster_broken) |
| brick | [damaged_plaster](https://polyhaven.com/a/damaged_plaster) |
| detail-a (red, green, blue) | [blue_painted_planks](https://polyhaven.com/a/blue_painted_planks), [dark_wood](https://polyhaven.com/a/dark_wood), [concrete_floor_worn_001](https://polyhaven.com/a/concrete_floor_worn_001) |
| detail-b (red, green, blue) | [green_metal_rust](https://polyhaven.com/a/green_metal_rust), [caban](https://polyhaven.com/a/caban), [bark_platanus](https://polyhaven.com/a/bark_platanus) |

The two detail files hold brightness only, one surface per color channel (`python3 -I tools/textures.py <folder> textures detail`).
The leaves are drawn by the game itself in `js/leaves.js`.

The two `menu-` pictures show the game's own cars, for the start screen: the small car and the pickup in `models/`
([credits](../models/SOURCES.md)).

The 1K originals were downloaded on 2026-12-26 from the copies at https://github.com/zuujis-cc0
(repositories `polyhaven-textures-*`), then converted with `tools/textures.py`.
