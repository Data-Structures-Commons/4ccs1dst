# Lists Problem Set (20 problems, 4 tiers)

## Tier 1: Easy

| # | Problem | Platform | Difficulty | List idea |
|---|---------|----------|------------|-----------|
| 1 | [26. Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | LeetCode | Easy | In-place compaction with a read pointer and a write pointer |
| 2 | [88. Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) | LeetCode | Easy | Merge from the back to avoid overwriting unread elements |
| 3 | [283. Move Zeroes](https://leetcode.com/problems/move-zeroes/) | LeetCode | Easy | Stable in-place partition |
| 4 | [Python: Lists](https://www.hackerrank.com/challenges/python-lists/problem) | HackerRank | Easy | Implement insert / remove / append / sort / pop / reverse commands on a list |
| 5 | [Dynamic Array](https://www.hackerrank.com/challenges/dynamic-array/problem) | HackerRank | Easy | A list of lists indexed by a computed value; practise append and indexed access |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | List idea |
|---|---------|----------|------------|-----------|
| 1 | [189. Rotate Array](https://leetcode.com/problems/rotate-array/) | LeetCode | Medium | Rotate by k with three reversals, O(1) extra space |
| 2 | [238. Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | LeetCode | Medium | Prefix and suffix products, no division |
| 3 | [56. Merge Intervals](https://leetcode.com/problems/merge-intervals/) | LeetCode | Medium | Sort, then extend or append to an output list |
| 4 | [C - GCD on Blackboard (ABC125 C)](https://atcoder.jp/contests/abc125/tasks/abc125_c) | AtCoder | ABC C | Prefix/suffix GCD lists to "remove" each element in O(1) |
| 5 | [D - All Assign Point Add (ABC278 D)](https://atcoder.jp/contests/abc278/tasks/abc278_d) | AtCoder | ABC D | Lazy "assign everything": a base value + only the touched indices, instead of rewriting the list |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | List idea |
|---|---------|----------|------------|-----------|
| 1 | [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | LeetCode | Medium | Prefix sums + hash map of counts (negatives rule out a sliding window) |
| 2 | [31. Next Permutation](https://leetcode.com/problems/next-permutation/) | LeetCode | Medium | Find the pivot, swap with the next larger value, reverse the suffix in place |
| 3 | [D - LOWER (ABC314 D)](https://atcoder.jp/contests/abc314/tasks/abc314_d) | AtCoder | ABC D | Point updates + "change all" ops: only the last global op matters, applied lazily at the end |
| 4 | [295A - Greg and Array](https://codeforces.com/problemset/problem/295/A) | Codeforces | ~1400 | Difference array used twice: once to count how often each operation runs, once to apply them |
| 5 | [1398C - Good Subarrays](https://codeforces.com/problemset/problem/1398/C) | Codeforces | ~1600 | Shift each a_i by −1 so the condition becomes "prefix sums equal"; count with a map |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | List idea |
|---|---------|----------|------------|-----------|
| 1 | [41. First Missing Positive](https://leetcode.com/problems/first-missing-positive/) | LeetCode | Hard | Use the list itself as a hash table (cyclic placement), O(n) time and O(1) space |
| 2 | [42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | LeetCode | Hard | Prefix-max / suffix-max lists, then reduce to two pointers |
| 3 | [327. Count of Range Sum](https://leetcode.com/problems/count-of-range-sum/) | LeetCode | Hard | Prefix-sum list + merge sort that counts pairs in range while merging |
| 4 | [Array Manipulation](https://www.hackerrank.com/challenges/crush/problem) | HackerRank | Hard | Range additions via a difference array, then one prefix-sum pass for the max |
| 5 | [1343D - Constant Palindrome Sum](https://codeforces.com/problemset/problem/1343/D) | Codeforces | ~1700 | For each mirrored pair, mark the target sums costing 0/1/2 changes with a difference array over [2, 2k] |