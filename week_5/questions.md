# Lists Problem Set

## Tier 1: Easy

| # | Problem | Platform | Difficulty | List idea |
|---|---------|----------|------------|-----------|
| 1 | [Python: Lists](https://www.hackerrank.com/challenges/python-lists/problem) | HackerRank | Easy | Implement insert / remove / append / sort / pop / reverse commands on a list |
| 2 | [Dynamic Array](https://www.hackerrank.com/challenges/dynamic-array/problem) | HackerRank | Easy | A list of lists indexed by a computed value; practise append and indexed access |
| 3 | [26. Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | LeetCode | Easy | In-place compaction with a read pointer and a write pointer |
| 4 | [283. Move Zeroes](https://leetcode.com/problems/move-zeroes/) | LeetCode | Easy | Stable in-place partition |
| 5 | [88. Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) | LeetCode | Easy | Merge from the back to avoid overwriting unread elements |
| 6 | [448. Find All Numbers Disappeared in an Array](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/) | LeetCode | Easy | Use the list as its own marker table: negate nums[\|v\|−1]; the slots still positive are the missing values |
| 7 | [303. Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) | LeetCode | Easy | Prefix-sum list with a leading 0, so each range sum is prefix[r+1] − prefix[l] |
| 8 | [1690D - Black and White Stripe](https://codeforces.com/problemset/problem/1690/D) | Codeforces | ~1000 | Prefix count of 'W' cells; the answer is the minimum of W[i+k] − W[i] over every length-k window |
| 9 | [C - Sum of product of pairs (ABC177 C)](https://atcoder.jp/contests/abc177/tasks/abc177_c) | AtCoder | ABC C | Rewrite the sum over i<j of A_i·A_j as A_i × (suffix sum after i), mod 1e9+7, in O(n) |
| 10 | [C - Not All Covered (ABC408 C)](https://atcoder.jp/contests/abc408/tasks/abc408_c) | AtCoder | ABC C | Difference array of turret coverage (+1 at L, −1 at R+1), one prefix-sum pass, answer is the minimum |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | List idea |
|---|---------|----------|------------|-----------|
| 1 | [189. Rotate Array](https://leetcode.com/problems/rotate-array/) | LeetCode | Medium | Rotate by k with three reversals, O(1) extra space |
| 2 | [48. Rotate Image](https://leetcode.com/problems/rotate-image/) | LeetCode | Medium | Rotate 90° in place: transpose by swapping across the diagonal, then reverse each row |
| 3 | [C - Chinese Restaurant (ABC268 C)](https://atcoder.jp/contests/abc268/tasks/abc268_c) | AtCoder | ABC C | For each dish, tally the 3 rotations that make someone happy in a count list indexed mod N, then take the max |
| 4 | [D - All Assign Point Add (ABC278 D)](https://atcoder.jp/contests/abc278/tasks/abc278_d) | AtCoder | ABC D | Lazy "assign everything": a base value + only the touched indices, instead of rewriting the list |
| 5 | [56. Merge Intervals](https://leetcode.com/problems/merge-intervals/) | LeetCode | Medium | Sort, then extend or append to an output list |
| 6 | [304. Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/) | LeetCode | Medium | 2D prefix sums with a padded row and column; each rectangle is an inclusion–exclusion of four corners |
| 7 | [Game of Two Stacks](https://www.hackerrank.com/challenges/game-of-two-stacks/problem) | HackerRank | Medium | Prefix sums of both stacks, then two pointers trading A's elements for B's (greedy on the smaller top is wrong) |
| 8 | [238. Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | LeetCode | Medium | Prefix and suffix products, no division |
| 9 | [C - GCD on Blackboard (ABC125 C)](https://atcoder.jp/contests/abc125/tasks/abc125_c) | AtCoder | ABC C | Prefix/suffix GCD lists to "remove" each element in O(1) |
| 10 | [816B - Karen and Coffee](https://codeforces.com/problemset/problem/816/B) | Codeforces | ~1400 | Difference array to count recipes per temperature, mark temperatures with count ≥ k, then prefix-sum the marks for range queries |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | List idea |
|---|---------|----------|------------|-----------|
| 1 | [D - LOWER (ABC314 D)](https://atcoder.jp/contests/abc314/tasks/abc314_d) | AtCoder | ABC D | Point updates + "change all" ops: only the last global op matters, applied lazily at the end |
| 2 | [31. Next Permutation](https://leetcode.com/problems/next-permutation/) | LeetCode | Medium | Find the pivot, swap with the next larger value, reverse the suffix in place |
| 3 | [Matrix Layer Rotation](https://www.hackerrank.com/challenges/matrix-rotation-algo/problem) | HackerRank | Hard | Peel each ring into a list, rotate it by r mod ring length, write it back; never simulate r single steps |
| 4 | [295A - Greg and Array](https://codeforces.com/problemset/problem/295/A) | Codeforces | ~1400 | Difference array used twice: once to count how often each operation runs, once to apply them |
| 5 | [2536. Increment Submatrices by One](https://leetcode.com/problems/increment-submatrices-by-one/) | LeetCode | Medium | 2D difference array: four corner updates per query, then row-wise and column-wise prefix sums to rebuild the grid |
| 6 | [D - Island Tour (ABC338 D)](https://atcoder.jp/contests/abc338/tasks/abc338_d) | AtCoder | ABC D | Circular difference array: each leg adds its detour penalty to the bridges on its short arc (split wrap-around ranges); answer = base + min |
| 7 | [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | LeetCode | Medium | Prefix sums + hash map of counts (negatives rule out a sliding window) |
| 8 | [1398C - Good Subarrays](https://codeforces.com/problemset/problem/1398/C) | Codeforces | ~1600 | Shift each a_i by −1 so the condition becomes "prefix sums equal"; count with a map |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | List idea |
|---|---------|----------|------------|-----------|
| 1 | [Array Manipulation](https://www.hackerrank.com/challenges/crush/problem) | HackerRank | Hard | Range additions via a difference array, then one prefix-sum pass for the max |
| 2 | [41. First Missing Positive](https://leetcode.com/problems/first-missing-positive/) | LeetCode | Hard | Use the list itself as a hash table (cyclic placement), O(n) time and O(1) space |
| 3 | [42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | LeetCode | Hard | Prefix-max / suffix-max lists, then reduce to two pointers |
| 4 | [1343D - Constant Palindrome Sum](https://codeforces.com/problemset/problem/1343/D) | Codeforces | ~1700 | For each mirrored pair, mark the target sums costing 0/1/2 changes with a difference array over [2, 2k] |
| 5 | [327. Count of Range Sum](https://leetcode.com/problems/count-of-range-sum/) | LeetCode | Hard | Prefix-sum list + merge sort that counts pairs in range while merging |
