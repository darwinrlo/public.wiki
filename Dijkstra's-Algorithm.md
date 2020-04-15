# Correctness Proof
## Notation
Let `G` denote the input graph. Per convention, let `V` and `E` denotes the sets of vertices and edges respectively.

Let `ORIGIN` denote the origin vertex.

For a vertex `x`:
* Let `ActualMinDistance(x)` denote the minimum distance of all paths in the graph from `ORIGIN` to x.
* Let `MinObservedDistance(x)` denote the minimum distance of all known paths.
* Let `ShortestKnownPath(x)` denote a path from `ORIGIN` to `x` with the minimum observed distance.
* Let `MinEdge(x, y)` denote the shortest edge between vertices `x` and `y`. If there are several options, it represents an unspecified one.

## Setup

Consider the following situation. There is a set of vertices, which we will refer to as `X`. The shortest path for each vertex in `X` is known, and accordingly, `MinObservedDistance(x) == ActualMinDistance(x)` for each vertex `x` in `X`.

## Adding a New Vertex

The algorithm is applied. It chooses an edge `MinEdge(u, v)` that crosses the boundary from `X` to `V - X` so as to minimize `ActualMinDistance(v) + Length(MinEdge(u, v))`. Then it sets `MinObservedDistance(v)` to this quantity and adds `w` to `X`.

## Analysis

I claim that `MinObservedDistance(v) == ActualMinDistance(v)`, which would make the path constructed by taking `ShortestKnownPath(v)` and appending `MinEdge(u, v)` one of the shortest paths from `ORIGIN` to `v`.

To see why, consider any other path `Path[1]` from `ORIGIN` to `v`. (We'll call the previous path `Path[0]`.) At some point along this path, since `ORIGIN` is in `X`, there has to be an edge that crosses the boundary between `X` and `V - X`. Let's denote this edge `Path[1].Segment(a, b)`. Then the length of this path can be expressed as:

`Path[1].Length = Path[1].Segment(ORIGIN, a).Length + Path[1].Segment(a, b).Length + Path[1].Segment(b, w).Length`

By setup, `a` was part of `X` before `v` was added, and hence, `MinObservedDistance(a) = ActualMinDistance(a)`. So `MinObservedDistance(a) <= Path[1].Segment(ORIGIN, a)`. So:

`Path[1].Length >= Path[1].Segment(ORIGIN, a).Length + Path[1].Segment(a, b).Length + Path[1].Segment(b, v).Length`

Note also that `(a, b)` was not chosen by the algorithm in the selection, which chose `(u, v)` instead. This means that `MinObservedDistance(v) <= MinObservedDistance(b)`. So:

`Path[1].Length >= MinObservedDistance(v) + Path[1].Segment(b, v).Length`

We know that distances are non-negative, so `Path[1].Segment(b, v).Length >= 0`. And we have:

`Path[1].Length >= MinObservedDistance(v)`

So any path from `ORIGIN` to `v` is no shorter than `MinObservedDistance(v)`, meaning `MinObservedDistance(v) = ActualMinDistance(v)`.

## Conclusion
We now know that, if we are given a set `X` in which `ActualMinDistance(x) = MinObservedDistance(x)`, the property will be maintained after the next vertex is added by algorithm... which puts us in the same situation again. So as long as we somehow construct an `X` with the aforesaid property, the property will be maintained through all additions of vertices to `X` by the algorithm.

Let `X` be initialized to a set containing just `ORIGIN` with `MinObservedDistance(ORIGIN) = 0`. `ActualMinDistance(ORIGIN) = 0` so the property holds, and by the previous reasoning, the property will be maintained through future additions to `X` by the algorithm.