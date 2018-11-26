# XOR

// TODO: put images

The XOR block is a little more complex than the AND or OR.

If an odd amount of inputs are receiving power, then this block emits power

## Inputs

By default this block will has the input sides on the left and the back.

By right-clicking this block, the inputs will alternate from left-back, left-right, back-right and left-back-right, then to left-back again.

## Outputs

This block has only one output.

This block will emit redstone only when an odd amount of the enabled inputs are receiving redstone input. If zero or two sides are receiving input, the output will be nothing.

### Signal vs Power

If the signal is disabled in the mod configuration:
  - If is a two-input: the output will be have the same strength as the only input.
  - If is a three-input: the output will be have the same strength as the right-side input.

For example, consider two inputs, a 4 input strength and a 9 input strength. The output would be zero.

For another example, consider two inputs, a 7 input strength and a 0 input strength. The output would be zero.
  - If signal is enabled (default), this block will emit redstone power of 15.
  - If signal is disabled, this block will emit redstone power of 7.

