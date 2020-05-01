[LeetCode](https://leetcode.com/problems/partition-equal-subset-sum/)

Let S = sum(nums). And let the top-level target sum be S/2. (If S is odd, then it is not possible to divide the array into two sub-arrays with the same sum.)

### Bottom-Up Solution Building
#### General Case

dp[i][j] if dp[i-1][j] or dp[i-1][j - nums[i]]. In the former case, the target sum j can be achieved by excluding nums[i]. In the latter case, the target sum j can be achieved by including nums[i].

Accordingly, dp[i][j] can be computed if dp[i-1][k] has been computed for all possible values of k (0 <= k <= S/2).

#### Base Cases
* dp[i][0] is true for all possible i. To achieve a target sum of 0, just exclude all elements from 0 to i. Note that dp[k][0] is true for all k > i as well.
* dp[0][j] is true only if nums[0] = j. It's false elsewhere.

Once we have populated the base cases, we can go ahead and compute dp for increasing values of i.

If dp[i][j] is true, then dp[i+1][j] is true, which in turn means that dp[i+2][j] is true. And so on. In general, if dp[i][j] is true, then dp[k][j] is true for k > i (and < len(nums)).