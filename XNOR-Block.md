# XNOR

// TODO: put images

The XNOR block is a little more complex than the NAND or NOR.

If an even amount of inputs are receiving power, then this block emits power

## Inputs

By default this block will has the input sides on the left and the back.

By right-clicking this block, the inputs will alternate from left-back, left-right, back-right and left-back-right, then to left-back again.

## Outputs

This block has only one output.

This block will emit redstone only when an even amount of the enabled inputs are receiving redstone input.

If one or three sides are receiving input, the output will be nothing.

### Signal vs Power

Whatever the _signal_ configuration be, the output will always be zero or 15.