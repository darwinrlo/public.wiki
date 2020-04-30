Algorithm
* Sort the intervals by start time. This puts overlapping intervals next to each other.
* Let the first interval of the sorted list be the working interval.
* Iterate through the remaining intervals. If an interval overlaps with the working interval, push out the end of the working interval if needed to encompass the interval. If we come across an interval that does not overlap with the working interval, add the working interval to the results list and set the new interval as the working interval.

Why do we need to add the working interval after the loop?