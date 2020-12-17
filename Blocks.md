# Ritual Circle

The Ritual Circle is a craftable block key to unlocking many other items through Aurumancy.

![](./images/ritual_circle.PNG)

Any stone blocks and glass blocks recognized by forge (using the forge:stone and forge:glass tags) is usable in the recipe.

# Teleportation Circle
_Ritual Crafting:_
* **Cost:** 162
* **Power:** 50 OP + 40 NP + 1 EP
* **Components:** Recall Wand, End Stone Bricks, Gold Block, Ink Sac

Teleportation circles can be used to travel great distances instantly. The Teleportation Circle block needs to be combined with four Sea Lantern and four Glazed Terracotta (of matching color) blocks to become a proper teleportation circle. Place the Sea Lanterns directly adjacent to the Teleportation Circle block on the same Y-level. Place the Terracotta in the corners to form a 3x3 horizontal square. This forms a Teleportation Circle of the color of the provided Terracotta blocks.

// TODO picture of teleportation circle

Use the Teleportation Circle block to activate it. When activated, the using player will be transported to the matching color Teleportation Circle in the same dimension. If there are multiple, a random one is chosen among the valid matches.

Note: The teleportation circle blocks are added to a list of blocks to check when they are placed. This means if it is moved or placed not by a player (piston, command, etc) it probably won't work as a destination.

# Mana Fertilizer
_Ritual Crafting:_
* **Cost:** 27
* **Power:** 17 OP + 1 NP
* **Components:** Oak Leaves, Bone Block, Gold Block, Bonemeal x 3

The Mana Fertilizer is used to speed up the growth of crops using mana. To be effective, mana must be stored (by using the block); up to 81 mana fits in the block. When filled, every 5 seconds the Mana Fertilizer will attempt to add growth to a random non-mature CropsBlock within 4 tiles.

// TODO picture of mana fertilizer

If it can't find a non-mature crop within range or if there is another Mana Fertilizer within range, nothing happens. Otherwise, the selected crop is grown (as if one bonemeal was applied) and there is a 25% chance that 1 mana is deducted from the Mana Fertilizer's pool.

# Scrying Cube

# Starlight Collector
