# GDIM 31 Final: 2D
## Devlogs
### Milestone 1
While playtesting Final 2D the cat kept catching on the seams between individual floor tiles, because every cell in the Ground and Platform TilemapCollider2D produced its own small box collider and the edges snagged the player's BoxCollider2D. I fixed it by setting usedByComposite = true on both tilemap colliders, adding a CompositeCollider2D with a static Rigidbody2D so the whole floor merges into one polygon, and assigning a frictionless PhysicsMaterial2D to the composite and to the player's collider in Player.cs, which removed the seams and stopped the box from sticking to the geometry.
<img width="721" height="717" alt="image" src="https://github.com/user-attachments/assets/105d2e0e-e2e8-4aae-9b3f-2709bd5c394e" />


### Milestone 2
TODO.

## Playtesting Reports
### Milestone 1
#### Report 1
https://hia-raym.itch.io/final-milestone1
All good.Work as well as the example.Time too long.
#### Report 2
https://donghul8-code.itch.io/final-3d-milestone1
Good,may be need a little improvement about the map,a little crowded.
### Milestone 2
#### Report 1
TODO.

#### Report 2
TODO.

## Open-Source Assets
- [Interior sprites](https://rcpstd.itch.io/interior-tileset-asset-pack-16x16)
- [Ninja cat sprites](https://opengameart.org/content/cat-fighter-sprite-sheet)
- [Food sprites](https://ghostpixxells.itch.io/pixelfood)
- [More food and item sprites](https://ipixl.itch.io/pixel-art-items-part-1)
