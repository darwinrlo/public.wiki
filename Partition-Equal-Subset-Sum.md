[LeetCode](https://leetcode.com/problems/partition-equal-subset-sum/)

Let S = sum(nums). And let the top-level target sum be S/2. (If S is odd, then it is not possible to divide the array into two sub-arrays with the same sum.)

### Bottom-Up Solution Building
dp[i][j] if dp[i-1][j] or dp[i-1][j - nums[i]]. In the former case, the target sum j can be achieved by excluding nums[i]. In the latter case, the target sum j can be achieved by including nums[i].

Accordingly, dp[i][j] can be computed if dp[i-1][k] has been computed for all possible values of k (0 <= k <= S/2).

If dp[i][j] is true, then dp[i+1][j] is true, which in turn means that dp[i+2][j] is true. And so on. In general, if dp[i][j] is true, then dp[k][j] is true for k > i (and < len(nums)).