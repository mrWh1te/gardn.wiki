<img src="https://i.ibb.co/M1b4VR9/gardn-initial-dependency-graph.png" alt="gardn Initial Dependency Graph" width="575" align="left" />

# Dependency Graph

Run `nx dep-graph` to launch a website to examine a Dependency Graph of all dependencies in the repo across all of its apps 
(circles) and libraries (squares). The arrow designates what one thing depends on (points too).

> Libs should not depend on apps. It's potential to grow into a circular dependency.