[LeetCode](https://leetcode.com/problems/k-closest-points-to-origin/)
[Repl](https://repl.it/@thefireskater/KClosestPointsToOrigin)

#### Naive Solution
Create an instance of a min-heap. Insert all elements into the min-heap, computing their distance from the origin and using it as the key for the min-heap. Then extract the top k elements.

The space complexity of this solution is O(n) -- every point is inserted into the heap. We can do better.

#### Optimized Solution

This solution uses O(k) space -- k of course being the size of the output. Instead of using a min-heap, use a max-heap. Insert the first k points into the max-heap. Then iterate through the remaining n-k points: If one is seen.

The max-heap is effectively our working solution. If while iterating through the remainder of the array we encounter something that should be in the bottom k points, it is the max of the working solution that we need to remove (and replace with the new point that we found).

#### Notes
* To use sqrt, it has to be imported, i.e. from math import sqrt.