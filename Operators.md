# Math

![Image of the Math node](http://i.imgur.com/vLszepR.png)

The Math-node computes a mathematical operation on any one or two signals. The currently supported operations are:

- Add
- Subtract
- Multiply
- Divide
- Sine _(unary)_
- Cosine _(unary)_
- Tangent _(unary)_
- Arcsine _(unary)_
- Arccosine _(unary)_
- Arctangent _(unary)_
- Power
- Logarithm
- Minimum
- Maximum
- Round _(unary)_
- Less Than
- Greater Than
- Modulo
- Absolute _(unary)_

The used operation is chosen from a drop-down menu in the node. When active, the clamp option limits the output of the node in the range 0..1.

## Inputs
1. Input A
2. Input B

Operations that are unary (use only one operand) consider only the first input.

## Outputs
1. Result
