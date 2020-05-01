[LeetCode: Insert Interval](https://leetcode.com/problems/insert-interval/)

[Solution](https://repl.it/@thefireskater/InsertInterval)

#### Algorithm
* Create an instance of a new list to serve as the result list.
* First, add all the intervals that end before the start of the new interval. The intervals after this will start at the same time or later than the new interval.
* If an interval starts at the same time or later than the new interval -- as all intervals from this point on do -- but before the end of the new interval, then it overlaps with the new interval. Merge the new interval with all intervals that start before the end of the new interval. Then add the merged interval to the result list.
* Then add the remaining intervals to the result list and return the result list.