# OR

// TODO: put images

The OR block is simple, if any of the inputs has power, then the output will emit redstone power.

## Inputs

By default this block will has the input sides on the left and the back.

By right-clicking this block, the inputs will alternate from left-back, left-right, back-right and left-back-right, then to left-back again.

## Outputs

This block has only one output.

This block will emit redstone only when any of the enabled inputs are receiving redstone input. If none of the side are getting powered, then this block emits nothing.

### Signal vs Power

If the signal is disabled in the mod configuration, this block will output the more powerful input that it is receiving.

For example, consider two inputs, a 4 input strength and a 9 input strength:
  - If signal is enabled (default), this block will emit redstone power of 15.
  - If signal is disabled, this block will emit redstone power of 9.

