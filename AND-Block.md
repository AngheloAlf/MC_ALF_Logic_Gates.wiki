# AND Block

// TODO: put images

The AND block is fair simple, if all the inputs has power, then the output will emit redstone power.

## Inputs

By default this block will has the input sides on the left and the back.

By right-clicking this block, the inputs will alternate from left-back, left-right, back-right and left-back-right, then to left-back again.

## Outputs

This block has only one output.

This block will emit redstone only when all of the enabled inputs are receiving redstone input. All other cases will emit nothing.

### Signal vs Power

If the signal is disabled in the mod configuration, this block will output the less powerful input that is receiving.

For example, consider two inputs, a 4 input strength and a 9 input strength:
  - If signal is enabled (default), this block will emit redstone power of 15.
  - If signal is disabled, this block will emit redstone power of 4.

