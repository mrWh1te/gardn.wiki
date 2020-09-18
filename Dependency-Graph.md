<img src="https://i.ibb.co/M1b4VR9/gardn-initial-dependency-graph.png" alt="gardn Initial Dependency Graph" width="575" align="left" />

# Dependency Graph

Run `nx dep-graph` to launch a website to examine a Dependency Graph of all dependencies in the repo across all of its apps 
(squares) and libraries (circles). The arrow designates what one thing depends on (points too).

> Libs should not depend on apps. It's potential to grow into a circular dependency. Therefore, in this graph, an arrow from a circle, pointing too a square, is a potential problem.

The circle between libraries `data` and `plant-helpers` is on the radar for potential circular dependency issues, but it's too early to act on.