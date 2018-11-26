This section will explain the block's functionalities.

# General

As you may already know, this mods aims to add some logic gate's functionalities as blocks that can interact with redstone. 

So, the block will emit redstone signal/power according to the redstone input they get. For example, the AND block will only output redstone signal/power if all of the inputs gets redstone signal/power.

Generally, only one (or maybe two) side(s) will output redstone, as the other sides may or may not input redstone.

## Change the redstone input

The side of the block that receive  the redstone input can be configured in-game. 

Just right-click a block and it will change the side from where takes the redstone input. 

So, if you don't like that the block's input are from the left side and the back, you can change it to left and right, or back and right, or even convert the two-input block into a three-input block.

# Strong or weak

All the blocks emit _strong_ redstone signals.

It is considered that this can be change in the mod configuration menu in the future.

# Signal vs Power

By default, when a block emits redstone, it will emit a redstone _signal_, like a repeater, which means the redstone will be fully powered (15).

The mod can be configured, in the main menu, that the blocks repeat the _power_ from their inputs. So the output will not be always 15, it maybe something in between.

For example, considering an OR block, and two inputs, one with 8 strength and the other with 3 strength:
- With _signal_ enabled, the output will be 15.
- With _signal_ disabled (the same as _power_ enabled), the output will be 8.
  - In the OR block, the output _power_ is the same as the strongest input.

# Details of each block

For details for how each blocks works, use the sidebar to navigate across the blocks.