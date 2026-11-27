# Week 4 - Pinwheel

![Pinwheel](documentation_pinwheel.png)
[▶ Watch the demo video](documentation_pinwheel.mp4)

## Concept
Pinwheel is inspired by the paper pinwheel toy I played with as a child. I wanted to capture the moment it catches the wind: bright colours spinning, blurring and fluttering. 256 small rectangular "blades" are arranged around the centre and slowly rotate, while the whole form breathes in and out.

## How it works
- **Sine and cosine:** two waves at slightly different speeds animate the pattern's radius and rotation, so it expands and contracts without ever exactly repeating.
- **Perlin noise:** each blade gets its own smooth noise value, which varies its distance from the centre, its width and its tilt, so the blades flutter like paper instead of moving in perfect sync.
- **Modulo:** creates repeating rhythms. `i % 4` gives each blade one of four toy colours (pink, green, blue, yellow), `i % 2` alternates long and short blades, and `i % 3` alternates blade heights.
- **Motion trails:** a transparent black background is drawn every frame, so earlier frames fade slowly, like the blur of a spinning pinwheel.
- **Shifting outlines:** the outline hue depends on each blade's number and on time, so a rainbow slowly travels around the form.

## Changes from the template
- Pinwheel theme with rectangular blades
- Modulo-based colour, length and height rhythms
- Noise-driven flutter on distance, width and angle
- Sine and cosine animation of the overall pattern
- Rainbow outlines, motion trails and slow rotation

## Reflection
Combining several simple repeating systems (waves, noise and modulo cycles) at different scales creates a complex result that still feels controlled. The modulo rhythms give the toy-like order, and noise adds the life.

## Attribution
Based on the Week 4 template by Ashley Hi (2026).