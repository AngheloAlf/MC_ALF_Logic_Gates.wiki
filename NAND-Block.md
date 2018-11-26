# NAND Block

// TODO: put images

The AND block is fair simple: If all the inputs have power, then the output will not emit redstone power, otherwise it will emit power.

## Inputs

By default this block will has the input sides on the left and the back.

By right-clicking this block, the inputs will alternate from left-back, left-right, back-right and left-back-right, then to left-back again.

## Outputs

This block has only one output.

This block will emit redstone when not all the enabled inputs are receiving redstone power.
If all the inputs are receiving power, then the output will be none.

### Signal vs Power

Whatever the _signal_ configuration be, the output will always be zero or 15.