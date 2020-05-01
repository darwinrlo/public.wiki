[LeetCode](https://leetcode.com/problems/partition-equal-subset-sum/)

Solution: [Bottom-Up Solution Building](https://repl.it/@thefireskater/PartitionEqualSubsetPartition)

Let S = sum(nums).

### Notes
* The target sum for the top-level problem is S/2.
* We only need to show that we can construct a subset of size S/2 with the top-level target sum. We can infer that the complement of the subset has a sum of S/2. (I believe we can make this assumption because the elements are given to be positive.)
* If S is odd, then there is no solution. At best, we'll have two partitions whose sums have a difference of 1.
* The base case for the recursive solution is when startIndex == len(nums)-1. The base case is true iff nums[startIndex] == targetSum. If the target sum dips below 0, then return false.
* When dividing S by 2, use // to get an integer. Non-integers cannot be used as indices.

### Recursive
Top-level: solve(nums, startIndex, S/2)

solve(nums, startIndex, targetSum) is true if solve(nums, startIndex+1, targetSum) or solve(nums, startIndex+1, targetSum - nums[startIndex]). The former explores the option of excluding num[startIndex] from the subset we're constructing. The latter explores the option of including num[startIndex].

### Top-Down Solution Building
In the call tree, a value for startIndex appears at most twice.

So solve(nums, startIndex, targetSum) for a given value of startIndex and targetSum appears in the call tree at most twice. Each value of targetSum appears with a given value of startIndex at most twice. So the time complexity is O(S/2 * len(nums) * 2) or just O(S * len(nums)).

### Bottom-Up Solution Building

#### General Case

dp[i][j] if dp[i-1][j] or dp[i-1][j - nums[i]]. In the former case, the target sum j can be achieved by excluding nums[i]. In the latter case, the target sum j can be achieved by including nums[i].

Accordingly, dp[i][j] can be computed if dp[i-1][k] has been computed for all possible values of k (0 <= k <= S/2).

#### Base Cases
* dp[i][0] is true for all possible i. To achieve a target sum of 0, just exclude all elements from 0 to i. Note that dp[k][0] is true for all k > i as well.
* dp[0][j] is true only if nums[0] = j. It's false elsewhere.

Once we have populated the base cases, we can go ahead and compute dp for increasing values of i.

If dp[i][j] is true, then dp[i+1][j] is true, which in turn means that dp[i+2][j] is true. And so on. In general, if dp[i][j] is true, then dp[k][j] is true for k > i (and < len(nums)).