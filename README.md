# Langton's Ant

Langton's Ant is a two-dimensional cellular automaton that demonstrates how complex behavior can emerge from a very simple set of rules.

Invented by Chris Langton in 1986, it consists of an ant moving across an infinite square grid of black and white cells. Despite having only a few simple rules, its movement produces surprisingly complex patterns.

## How It Works

The ant moves across a grid of cells, following three basic rules:

1. If the ant is on a **white cell**, it turns 90° clockwise, changes the cell to black, and moves forward one step.
2. If the ant is on a **black cell**, it turns 90° counterclockwise, changes the cell to white, and moves forward one step.

These rules are applied repeatedly, one step at a time.

## Emergent Behavior

Langton's Ant exhibits three distinct phases of behavior:

- **Initial phase:** The ant creates simple, often symmetrical patterns.
- **Chaotic phase:** The movement becomes increasingly complex and unpredictable.
- **Highway phase:** After approximately 10,000 steps, the ant typically begins building a repeating diagonal pattern known as the highway.

This transition from seemingly random movement to an organized structure is one of the most interesting properties of the system.

## References

- [Langton's Ant – Wikipedia](https://en.wikipedia.org/wiki/Langton%27s_ant)
- [Chris Langton](https://en.wikipedia.org/wiki/Christopher_Langton)
