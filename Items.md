Each item listed here has a "use cost" in mana, a "use type", and a "cooldown" in seconds. The use types are as follows.

* Passive: The item cannot be actively used.
* Instant: Right clicking with the item has an immediate effect.
* Charged: You must hold down the use button to charge the item like a bow or trident.
* Block: Use the item on a block like a hoe.

***

# Wand of Storms
_Use cost:_ 5  
_Use type:_ Instant  
_Cooldown:_ 0.75s  
_Ritual Crafting:_
* **Cost:** 256
* **Power:** 30 OP
* **Components:** Stick, Iron bars x 4, Phantom Membrane

![](./images/storm_wand.png)

The Wand of Storms conjures a lightning strike at the block being looked at within 100 blocks.

# Arrow Barrage Wand
_Use cost:_ 2  
_Use type:_ Charged  
_Cooldown:_ 0.5s  
_Ritual Crafting:_
* **Cost:** 54
* **Power:** 21 OP
* **Components:** Arrow, Oak Log, String x 3

![](./images/arrow_wand.PNG)

The Arrow Barrage Wand shoots 10 arrows with a randomized velocity and mild inaccuracy. Each arrow does 6 damage. Note: Entities have a damage cooldown, so only one arrow can damage a single entity at a time; the most damage this wand can do to one thing is 6 (3 hearts).

# Wand of NULL
_Use cost:_ 0  
_Use type:_ Passive  
_Cooldown:_ 1s

The Wand of NULL is a craftable magic item.

![](./images/null_wand.PNG)

The Wand of NULL does nothing. Seriously, there's nothing to see here.

# Air-jump Wand
_Use cost:_ 1  
_Use type:_ Instant  
_Cooldown:_ 0.25s  
_Ritual Crafting:_
* **Cost:** 100
* **Power:** 5 OP
* **Components:** Oak Log, Honey Block, Slime Ball

![](./images/jump_wand.PNG)

The Air-jump Wand allows a user to "jump" in mid-air. The jump resets the user's Y-velocity and fall distance, so if used skillfully can mitigate a lot of fall damage.

# Wand of Fireballs
_Use cost:_ 9  
_Use type:_ Charged  
_Cooldown:_ 5s  
_Ritual Crafting:_
* **Cost:** 495
* **Power:** 57 OP + 29 NP
* **Components:** TNT, Magma Cream x 3, Blaze Rod

![](./images/fireball_wand.PNG)

The Wand of Fireballs shoots a fireball roughly equivalent to a Ghast's in the direction being looked in.

# Teleportation Wand
_Use cost:_ 12  
_Use type:_ Charged  
_Cooldown:_ 2.5s  
_Ritual Crafting:_
* **Cost:** 495
* **Power:** 61 OP
* **Components:** Stick, Ender Pearl x 2, Black Wool

![](./images/teleport_wand.PNG)

The Teleportation Wand transports the user to the first block within 100 blocks of the user's line of sight. Note: if there are no blocks, the user is teleported 100 blocks in that direction; use with caution.

# Wand of Location Recall
_Use cost:_ 18  
_Use type:_ Instant  
_Cooldown:_ 10s  
_Ritual Crafting:_
* **Cost:** 990
* **Power:** 50 OP + 10 np
* **Components:** Teleportation Wand, Ender Eye x 2, Diamond

![](./images/recall_wand.PNG)

The Recall Wand brings the user back to a pre-specified place in the same dimension. On the first use, the recall position is set to the user's current position. Thereafter, when used, the wand instantly teleports the user to the recall spot. (Untested what the wand does with different dimension). Currently there is no way to reset the recall spot.

# Manameter
_Use cost:_ 0  
_Use type:_ Block  
_Cooldown:_ 0s  
The Manameter is a craftable item used to measure the stored mana in a block, or the mana of the player holding it.

![](./images/mana_meter.PNG)

When used on a block, the Manameter tells the player how much mana is stored in the block. If the block does not have the stored_mana property, it instead tells the player how much mana they have in total.