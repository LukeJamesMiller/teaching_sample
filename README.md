# Dijkstra's Algorithm: Teaching Sample

A 20-minute lesson on Dijkstra's algorithm for CSC 208 Discrete Structures I.

Luke Miller

## Files

- `Dijkstra_Algorithm_Teaching_Sample.pdf` holds the slides.

GitHub shows the PDF in the browser. Click the file name to view it.

## The Lesson

A video game must move four NPCs from their spawn locations to one rally point. Terrain slows movement. The lesson turns that problem into a weighted graph and solves it with one run of Dijkstra's algorithm.

1. Start with the game problem: four NPCs must reach one rally point.
2. Model the map as a weighted graph.
3. Run Dijkstra's algorithm on that graph by hand.
4. Count what one run costs.
5. Compare Dijkstra with breadth-first search, A*, and D*.

## The Example Graph

The graph has 7 vertices and 8 edges. Vertices A, B, C, and D are the NPCs. Vertices X and Y are waypoints. Vertex R is the rally point. Weights are seconds.

| Edge | Weight |
|------|--------|
| A–B  | 3 |
| B–C  | 2 |
| B–X  | 4 |
| C–X  | 3 |
| X–Y  | 1 |
| C–R  | 8 |
| Y–R  | 3 |
| Y–D  | 2 |

## The Result

One run from R gives every NPC its shortest time and its route.

| Vertex | dist | prev |
|--------|------|------|
| R | 0  | None |
| Y | 3  | R |
| X | 4  | Y |
| D | 5  | Y |
| C | 7  | X |
| B | 8  | X |
| A | 11 | B |

## Takeaways

- Dijkstra finds a shortest path from one source to every vertex.
- Every weight must be 0 or more.
- With the queue as a plain list, one run costs O(n² + m).
- One run from the rally point routes every NPC.
- For one NPC and one target, A* does less work.
