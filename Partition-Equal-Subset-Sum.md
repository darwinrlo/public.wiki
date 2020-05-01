[LeetCode](https://leetcode.com/problems/partition-equal-subset-sum/)

### Bottom-Up Solution Building
If dp[i][j] is true, then dp[i+1][j] is true, which in turn means that dp[i+2][j] is true. And so on. In general, if dp[i][j] is true, then dp[k][j] is true for k > i (and < len(nums)).