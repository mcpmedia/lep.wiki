## Balance
Primarily for adjusting output amounts
## Compacting
Lossless exchanges for better inventory management
### Ice
```
[I][I]
[I][I] <=> [P]
```
`[I] Ice`
`[P] Packed Ice`
```
[P][P]
[P][P] <=> [B]
```
`[P] Packed Ice`
`[B] Blue Ice`
### Stones
```
[C][C]
[C][C] <=> [D]
```
`[C] Cobblestone`
`[D] Cobbled Deepslate`

_Provides a way to store cobblestone more efficiently, also disallowing cobbled deepslate to be used for stone tools._
### Sticks
```
[S]   [S]
[S][S][S] <=> [L]
[S]   [S]
```
`[S] Stick`
`[L] Ladder`

_The scarcity of sticks is addressed by increased output amount._
### Bone
```
[B] 
[B] / [B][B][B] <=> [L]
[B]
```
`[B] Bone`
`[L] Bone Block`
```
[W] => 9 × [S]
```
`[W] Wool (of variety)`
`[S] String`
### String
```
9 × [S] => [W]
```
`[S] String`
`[W] White Wool`
```
[W] => 9 × [S]
```
`[W] Wool (of variety)`
`[S] String`
### Nether Wart
```
[B][B]
[B][B] <=> [W]
```
`[B] Nether Wart Block`
`[W] Nether Wart`

_There shall be a way to compactly store nether wart, while harvesting from the nether shall not be overtuned._
### Nether Brick
```
[A][A]
[A][A] => [X]
```
`[A] Netherrack / Nether Brick`
`[X] Nether Bricks`
### Material Blocks
```
[A] <=> 4 × [X]
```
`[A] Bricks (of variety) / Clay Block / Nether Quartz Block (of variety) / Purpur Block / Prismarine Block (of variety)`
`[X] Material (of respective variety)`
### Stairs
```
[A] <=> 3 × [X]
```
`[A] Bricks Stairs (of variety) / Nether Quartz Stairs (of variety) / Purpur Stairs / Prismarine Stairs (of variety)`
`[X] Material (of respective variety)`
### Slabs
```
[A] <=> 2 × [X]
```
`[A] Bricks Stairs (of variety) / Nether Quartz Stairs (of variety) / Purpur Stairs / Prismarine Stairs (of variety)`
`[X] Material (of respective variety)`
### Copper
```
[B] => 9 × [C]
```
`[B] Copper Block (of variety)`
`[C] Copper Ingot`
### Glowstone Dust
```
[G] => 4 × [D]
```
`[G] Glowstone`
`[D] Glowstone Dust`
## Composting (Temporary)
Composting of dead-end organic materials.
### Meats
```
[A] => 2 * [M]
```
`[A] Rotten Flesh / Pufferfish / Tropical Fish`
`[M] Moss Carpet`
### Organs
```
[A] => [M]
```
`[A] Spider Eye / Fermented Spider Eye / Rabbit's Foot`
`[M] Moss Carpet`
## Mini-Crafting
Implements more recipes into 2×2 format
## Recovery
Lossy extraction of primary material
### Carpets / Layers
```
[C][C][C]
[C][C][C] => [X]
[C][C][C]
```
`[C] Carpet / Layer (of variety)`
`[X] Moss Block / Snow Block / Wool Block (of respective variety)`
## Redstone
Redstone-related changes
## Simplification
Eliminates unnecessary complications
## Stonecutting
Amount adjustment and universal stonecutting.