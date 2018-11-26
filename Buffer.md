# Buffer

// TODO: put images

The buffer block is like a repeater, but with this implementation, the redstone input does not have to came from the back, it can came from the left or right side.

This behavior can be useful when, in a small place, you need to repeat the signal and need to rotate it too. 

## Inputs

By default this block will has the input side on the left.

By right-clicking this block, the inputs will alternate from left, back and right, then to left again.

## Outputs

This block has only one output.

This block will emit redstone when the input side is receiving signal.

### Signal vs Power

If the signal is disabled in the mod configuration, this block will output the same power as the input.