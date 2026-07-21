# Langton's Ant
 
A small Python/NumPy simulation of [Langton's Ant](https://en.wikipedia.org/wiki/Langton%27s_ant), a two-dimensional Turing machine known for producing complex, emergent behavior from a trivially simple rule set.
 
## Rules
 
A single "ant" moves on a grid of white and black cells:
 
- On a **white** cell: turn 90° right, flip the cell to black, move forward.
- On a **black** cell: turn 90° left, flip the cell to white, move forward.
Starting from an all-white grid, the ant's path goes through three phases:
 
1. **~500 steps** — simple, symmetric patterns.
2. **~10,000 steps** — chaotic, seemingly random growth.
3. **Indefinitely after that** — the ant settles into building a repeating diagonal "highway" that extends forever.

<video controls width="500">
  <source src="animation1.mp4" type="video/mp4">
</video>

<video controls width="500">
  <source src="animation2.mp4" type="video/mp4">
</video>
