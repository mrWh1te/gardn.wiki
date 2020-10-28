<a href="https://i.imgur.com/rbQll6I.png" target="_blank"><img src="https://i.imgur.com/rbQll6I.png" alt="Gardn Dependency Graph" align="left" width="450" /></a>

# Dependency Graph
The dependency graph as of this [commit](https://github.com/mrWh1te/gardn/tree/36a8368ec674f97b930360d95b1ad39a0bb721b4).

## Generate
Run `nx dep-graph` to launch a website to examine a Dependency Graph of the dependencies in the repo between its apps 
(squares) and libraries (circles). The arrow designates what one thing depends on (points too).

> Libs should not depend on apps. It's potential to grow into a circular dependency. Therefore, in this graph, an arrow from a circle, pointing too a square, is a potential problem.

The circle between libraries `data` and `plant-helpers` is on the radar for potential circular dependency issues, but it's too early to act on.