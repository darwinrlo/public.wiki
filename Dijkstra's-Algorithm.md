# Notation
Let `G` denote the input graph. Per convention, let `V` and `E` denotes the sets of vertices and edges respectively.

Let `ORIGIN` denote the origin vertex.

For a vertex `x`:
* Let `ActualMinDistance(x)` denote the minimum distance of all paths in the graph from `ORIGIN` to x.
* Let `MinObservedDistance(x)` denote the minimum distance of all known paths.
* Let `ShortestKnownPath(x)` denote a path from `ORIGIN` to `x` with the minimum observed distance.
* Let `MinEdge(x, y)` denote the shortest edge between vertices `x` and `y`.

# Setup

Consider the following situation. There is a set of vertices, which we will refer to as `X`. The shortest path for each vertex in `X` is known, and accordingly, `MinObservedDistance(x) == ActualMinDistance(x)` for each vertex `x` in `X`.

# The Move

The algorithm is applied. It chooses an edge `MinEdge(v, w)` that crosses the boundary from `X` to `V - X` so as to minimize `ActualMinDistance(v) + Length(MinEdge(v, w))`. Then it sets `MinObservedDistance(w)` to this quantity and adds `w` to `X`.

# Claim

I claim that `MinObservedDistance(w) == ActualMinDistance(w)`, which would make the path constructed by taking `ShortestKnownPath(v)` and appending `MinEdge(v, w)` one of the shortest paths from `ORIGIN` to `w`.

To see why, consider any other path `P[1]` from `ORIGIN` to `w`. At some point along this path, since `ORIGIN` is in `X`, there has to be an edge that crosses the boundary between `X` and `V - X`. Let's call this edge `Path[1].Segment(a, b)`. Then the length of this path can be expressed as:

`Length(Path[1]) = Length(Path[1].Segment(ORIGIN, a)) + Length(Path[1].Segment(a, b)) + Length(Path[1].Segment(b, w))`