# Notation
Let `G` denote the input graph. Per convention, let `V` and `E` denotes the sets of vertices and edges respectively.

Let `ORIGIN` denote the origin vertex.

For a vertex `x`:
* Let `ActualMinDistance(x)` denote the minimum distance of all paths in the graph from `ORIGIN` to x.
* Let `MinObservedDistance(x)` denote the minimum distance of all known paths.
* Let `ShortestKnownPath(x)` denote a path from `ORIGIN` to `x` with the minimum observed distance.

# Setup

Consider the following situation. There is a set of vertices, which we will refer to as `X`. The shortest path for each vertex in `X` is known, and accordingly, `MinObservedDistance(x) == ActualMinDistance(x)` for each vertex `x` in `X`.

# The Move

The algorithm is applied. It chooses an edge `(v, w)` that crosses the boundary from `X` to `V - X` so as to minimize `ActualMinDistance(v) + Length(Edge(v, w))`. Then it sets `MinObservedDistance(w)` to this quantity and adds `w` to `X`.

# Claim

I claim that `MinObservedDistance(w) == ActualMinDistance(w)`, which would make the path constructed by taking `ShortestKnownPath(v)` and appending `Edge(v, w)` one of the shortest paths from `ORIGIN` to `w`.

To see why, consider any other path from `ORIGIN` to `w`.