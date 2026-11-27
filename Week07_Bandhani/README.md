# Week 7 - Bandhani

![Bandhani](documentation_bandhani.png)
[▶ Watch the demo video](documentation_bandhani.mp4)


## Concept
Bandhani is a traditional tie-dye craft from Gujarat and Rajasthan. Tiny points of cloth are pinched and tied with thread before dyeing, leaving patterns of small dots on red cloth. In this sketch, autonomous agents act like the hands of the artisan, tying dots across a red cloth that grows into a mandala-like motif.

## How it works
The sketch is built on a cybernetic loop of **sense, update and render**: the system reads back what it has drawn and uses it to decide what to do next.
- **Sense:** each agent checks how bright the canvas is a few pixels ahead of it.
- **Update:** if it sees a bright dot ahead, it turns away; on empty red cloth it keeps going.
- **Render:** an agent only ties a new dot where the cloth around it is empty.

This is **negative feedback**: the more dots there are in an area, the less likely agents are to add more there. Evenly spaced dots, like hand-tied cloth, emerge without any agent knowing the overall pattern. Each dot is repeated 8 times around the centre, and the colours alternate between cream and yellow in rings.

**Controls:** click to start a new cloth.

## Changes from the template
- Agents tie separate dots instead of drawing continuous trails
- Agents sense ahead instead of directly underneath, using average brightness
- Negative feedback controls both steering and where dots are placed
- 8-way rotational symmetry and cream/yellow rings
- No fade: the cloth keeps every dot, like dye

## Reflection
The first version tied dots too often, and they merged into lines. Adding a check for empty space around each agent made the spacing emerge on its own. This mirrors how negative feedback stabilises a system, like a thermostat. It made me think of craft traditions as rule-based systems: artisans follow simple local rules, and complex patterns emerge across the cloth.

## Attribution
Based on the Week 7 Steersman template by Ashley Hi (2026). Inspired by the bandhani textile tradition of Gujarat and Rajasthan.