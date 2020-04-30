[LeetCode: Merge Intervals](https://leetcode.com/problems/merge-intervals/)

[Solution](https://repl.it/@thefireskater/Merge-Intervals)

#### Algorithm
Sort the intervals by start time. This puts overlapping intervals next to each other.

Let the first interval of the sorted list be the working interval.

Iterate through the remaining intervals. If an interval overlaps with the working interval, push out the end of the working interval if needed to encompass the interval. If we come across an interval that does not overlap with the working interval, add the working interval to the results list and set the new interval as the working interval.

#### After the loop completes, has the working interval been added to the results list?

The last interval is processed in the last iteration of the loop. There are two possibilities: Either the last interval overlaps with the working interval or it doesn't. If it does, then the working interval is updated in the last loop iteration and needs to be added to the results list after the loop completes. If it does not, then the working interval is added to the results list and the last interval is set to be the working interval in the last loop iteration, which will need to be added after the loop completes. In either case, the working interval at the termination of the loop needs to be added to the results list.

#### Why does sorting the intervals by start put overlapping intervals next to each other?

Say we have intervals A and C and they overlap. Then if there is an interval B in between A and C, it also overlaps with A. In other words, no non-overlapping intervals separate two overlapping intervals.

Proof. If B is between A and C, it means that B.start >= A.start and B.start <= C.start. We know that A and C overlap so C.start <= A.end. Since B.start <= C.start and C.start <= A.end, B.start <= A.end, which along with B.start >= A.start means B overlaps with A. (Note that B doesn't necessarily overlap with C.)

Say we have intervals A, B, and C. Then if B does not overlap with either A or C, A does not overlap with C.

Proof. B.end >= B.start and B.start > A.end and B.end < C.start. So A.end < C.start, which means A and C do not overlap.