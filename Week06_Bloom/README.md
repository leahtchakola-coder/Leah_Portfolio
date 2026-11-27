# Week 6 - Bloom

![Bloom](documentation_bloom.png)
[▶ Watch the demo video](documentation_bloom.mp4)

## Concept
Bloom turns Conway's Game of Life into a garden. Yellow dots grow outward from the centre in mirrored, flower-like patterns that open, change and fade.

## How it works
- **Cellular automaton:** the grid follows Conway's rules. A live cell survives with 2 or 3 neighbours, and a dead cell is born with exactly 3.
- **Symmetry:** every cell is planted with 4-way mirror symmetry. Conway's rules treat every direction the same, so a symmetric pattern stays symmetric as it evolves. Simple random seeds in the centre grow into kaleidoscope-like "flowers".
- **Age as memory:** instead of storing only alive (1) or dead (0), each cell stores how many generations it has survived. New cells are small, pale dots, and older cells grow bigger and more golden. You can see which parts of the pattern are stable and which are new growth.

**Controls:** click or drag to plant cells (mirrored), press R for a new flower.

## Changes from the template
- Square canvas, with the pattern starting from a small seed in the centre
- 4-way mirror symmetry when planting
- Cells store age, and age is mapped to dot size and colour
- Yellow dots on a dark green background instead of squares
- Clicking plants cells instead of toggling them, and R resets

## Reflection
The most interesting discovery was that symmetry is preserved by the rules themselves: I only make the starting pattern symmetric, and the system does the rest. It shows how a global pattern can emerge from purely local rules.

## Attribution
Based on the Week 6 Game of Life template by Ashley Hi (2026). Rules of the Game of Life by John Conway (1970).