# Sorting Algorithms Problem Set

Builds up from implementing the classic sorts, to custom comparators and partitioning, to linear-time sorts (counting / bucket / radix), and finally to inversion counting and sorting by swaps.

---

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Sorting idea |
|---|---------|----------|------------|--------------|
| 1 | [977. Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/) | LeetCode | Easy | Merge step from both ends in O(n) instead of re-sorting |
| 2 | [1122. Relative Sort Array](https://leetcode.com/problems/relative-sort-array/) | LeetCode | Easy | Counting sort with a custom order |
| 3 | [Insertion Sort - Part 1](https://www.hackerrank.com/challenges/insertionsort1/problem) | HackerRank | Easy | Implement one insertion step by shifting elements right |
| 4 | [Quicksort 1 - Partition](https://www.hackerrank.com/challenges/quicksort1/problem) | HackerRank | Easy | Implement the partition step around a pivot |
| 5 | [339A - Helpful Maths](https://codeforces.com/problemset/problem/339/A) | Codeforces | ~800 | Parse, sort, rebuild the string (or count digits 1–3) |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Sorting idea |
|---|---------|----------|------------|--------------|
| 1 | [912. Sort an Array](https://leetcode.com/problems/sort-an-array/) | LeetCode | Medium | Write merge sort / heap sort / randomised quicksort without built-ins; compare worst cases |
| 2 | [75. Sort Colors](https://leetcode.com/problems/sort-colors/) | LeetCode | Medium | Dutch national flag: three-way partition in one pass |
| 3 | [179. Largest Number](https://leetcode.com/problems/largest-number/) | LeetCode | Medium | Custom comparator a+b vs b+a; why it is transitive |
| 4 | [C - Standings (ABC308 C)](https://atcoder.jp/contests/abc308/tasks/abc308_c) | AtCoder | ABC C | Sort by success rate with an exact cross-multiplication comparator (no floating point) |
| 5 | [1324D - Pair of Topics](https://codeforces.com/problemset/problem/1324/D) | Codeforces | 1400 | Sort c_i = a_i − b_i, then count pairs with two pointers / binary search |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Sorting idea |
|---|---------|----------|------------|--------------|
| 1 | [D - "redocta".swap(i,i+1) (ABC264 D)](https://atcoder.jp/contests/abc264/tasks/abc264_d) | AtCoder | ABC D | First look at inversions: minimum adjacent swaps = inversion count |
| 2 | [Minimum Swaps 2](https://www.hackerrank.com/challenges/minimum-swaps-2/problem) | HackerRank | Medium | Arbitrary swaps: answer = n − (number of cycles) in the permutation |
| 3 | [Fraudulent Activity Notifications](https://www.hackerrank.com/challenges/fraudulent-activity-notifications/problem) | HackerRank | Medium | Sliding-window median via counting sort over a small value range |
| 4 | [164. Maximum Gap](https://leetcode.com/problems/maximum-gap/) | LeetCode | Medium | Linear time: bucket sort (pigeonhole) or radix sort |
| 5 | [1430E - String Reversal](https://codeforces.com/problemset/problem/1430/E) | Codeforces | 1900 | Map each character to its target position, then count inversions with a BIT |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Sorting idea |
|---|---------|----------|------------|--------------|
| 1 | [493. Reverse Pairs](https://leetcode.com/problems/reverse-pairs/) | LeetCode | Hard | Modified merge sort: count pairs with a[i] > 2·a[j] before merging |
| 2 | [1505. Minimum Possible Integer After at Most K Adjacent Swaps On Digits](https://leetcode.com/problems/minimum-possible-integer-after-at-most-k-adjacent-swaps-on-digits/) | LeetCode | Hard | Greedy digit selection; BIT tracks how far each digit has shifted |
| 3 | [F - Sorting Color Balls (ABC261 F)](https://atcoder.jp/contests/abc261/tasks/abc261_f) | AtCoder | ABC F | Total inversions minus same-colour inversions |
| 4 | [C - Swaps 2 (ARC120 C)](https://atcoder.jp/contests/arc120/tasks/arc120_c) | AtCoder | ARC C | Transform A_i + i so the operation becomes a plain adjacent swap, then count inversions |
| 5 | [1585D - Yet Another Sorting Problem](https://codeforces.com/problemset/problem/1585/D) | Codeforces | 1900 | 3-cycles preserve permutation parity; answer depends on inversion parity and duplicates |