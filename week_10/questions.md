# Sorting Algorithms Problem Set

Builds up from implementing the classic sorts, to custom comparators and partitioning, to linear-time sorts (counting / bucket / radix), and finally to inversion counting and sorting by swaps.

---

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Sorting idea |
|---|---------|----------|------------|--------------|
| 1 | [Insertion Sort - Part 1](https://www.hackerrank.com/challenges/insertionsort1/problem) | HackerRank | Easy | Implement one insertion step by shifting elements right |
| 2 | [Quicksort 1 - Partition](https://www.hackerrank.com/challenges/quicksort1/problem) | HackerRank | Easy | Implement the partition step around a pivot |
| 3 | [977. Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/) | LeetCode | Easy | Merge step from both ends in O(n) instead of re-sorting |
| 4 | [339A - Helpful Maths](https://codeforces.com/problemset/problem/339/A) | Codeforces | ~800 | Parse, sort, rebuild the string (or count digits 1–3) |
| 5 | [1122. Relative Sort Array](https://leetcode.com/problems/relative-sort-array/) | LeetCode | Easy | Counting sort with a custom order |
| 6 | [1331. Rank Transform of an Array](https://leetcode.com/problems/rank-transform-of-an-array/) | LeetCode | Easy | Sort a deduplicated copy and map each value to its rank; equal values share a rank |
| 7 | [Big Sorting](https://www.hackerrank.com/challenges/big-sorting/problem) | HackerRank | Easy | Compare numeric strings by length first, then lexicographically; never convert to int |
| 8 | [976. Largest Perimeter Triangle](https://leetcode.com/problems/largest-perimeter-triangle/) | LeetCode | Easy | Sort descending; only adjacent triples need checking (argue why) |
| 9 | [1849B - Monsters](https://codeforces.com/problemset/problem/1849/B) | Codeforces | ~1000 | Only a_i mod k matters (0 counts as k): sort by that key descending, ties by index; stability matters |
| 10 | [C - Sort (ABC350 C)](https://atcoder.jp/contests/abc350/tasks/abc350_c) | AtCoder | ABC C | Selection sort with a position array: at most N−1 swaps, output each one; keep pos[] in sync |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Sorting idea |
|---|---------|----------|------------|--------------|
| 1 | [912. Sort an Array](https://leetcode.com/problems/sort-an-array/) | LeetCode | Medium | Write merge sort / heap sort / randomised quicksort without built-ins; compare worst cases |
| 2 | [75. Sort Colors](https://leetcode.com/problems/sort-colors/) | LeetCode | Medium | Dutch national flag: three-way partition in one pass |
| 3 | [The Full Counting Sort](https://www.hackerrank.com/challenges/countingsort4/problem) | HackerRank | Medium | Stable counting sort of records: buckets keep input order; replace first-half strings with '-' |
| 4 | [969. Pancake Sorting](https://leetcode.com/problems/pancake-sorting/) | LeetCode | Medium | Selection sort using only prefix reversals: at most 2 flips to place each maximum |
| 5 | [C - K Swap (ABC254 C)](https://atcoder.jp/contests/abc254/tasks/abc254_c) | AtCoder | ABC C | Swaps of i and i+K split the array into K chains: sort each residue class independently, then check the whole array is sorted |
| 6 | [451B - Sort the Array](https://codeforces.com/problemset/problem/451/B) | Codeforces | 1300 | Compare with the sorted copy; reverse the first..last mismatch segment and re-check |
| 7 | [179. Largest Number](https://leetcode.com/problems/largest-number/) | LeetCode | Medium | Custom comparator a+b vs b+a; why it is transitive |
| 8 | [C - Standings (ABC308 C)](https://atcoder.jp/contests/abc308/tasks/abc308_c) | AtCoder | ABC C | Sort by success rate with an exact cross-multiplication comparator (no floating point) |
| 9 | [D - Megalomania (ABC131 D)](https://atcoder.jp/contests/abc131/tasks/abc131_d) | AtCoder | ABC D | Sort jobs by deadline (exchange argument), then check the running finish time against each deadline |
| 10 | [1324D - Pair of Topics](https://codeforces.com/problemset/problem/1324/D) | Codeforces | 1400 | Sort c_i = a_i − b_i, then count pairs with two pointers / binary search |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Sorting idea |
|---|---------|----------|------------|--------------|
| 1 | [D - "redocta".swap(i,i+1) (ABC264 D)](https://atcoder.jp/contests/abc264/tasks/abc264_d) | AtCoder | ABC D | First look at inversions: minimum adjacent swaps = inversion count |
| 2 | [Minimum Swaps 2](https://www.hackerrank.com/challenges/minimum-swaps-2/problem) | HackerRank | Medium | Arbitrary swaps: answer = n − (number of cycles) in the permutation |
| 3 | [Fraudulent Activity Notifications](https://www.hackerrank.com/challenges/fraudulent-activity-notifications/problem) | HackerRank | Medium | Sliding-window median via counting sort over a small value range |
| 4 | [164. Maximum Gap](https://leetcode.com/problems/maximum-gap/) | LeetCode | Medium | Linear time: bucket sort (pigeonhole) or radix sort |
| 5 | [1545A - AquaMoon and Strange Sort](https://codeforces.com/problemset/problem/1545/A) | Codeforces | 1500 | Each element must move an even distance: per value, odd/even position counts must match the sorted array |
| 6 | [324. Wiggle Sort II](https://leetcode.com/problems/wiggle-sort-ii/) | LeetCode | Medium | Quickselect the median, then 3-way partition through a virtual index mapping; trap: equal medians end up adjacent |
| 7 | [1665. Minimum Initial Energy to Finish Tasks](https://leetcode.com/problems/minimum-initial-energy-to-finish-tasks/) | LeetCode | Hard | Exchange argument: compare two adjacent tasks to derive the key (minimum − actual), sort by it descending, then simulate |
| 8 | [1430E - String Reversal](https://codeforces.com/problemset/problem/1430/E) | Codeforces | 1900 | Map each character to its target position, then count inversions with a BIT |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Sorting idea |
|---|---------|----------|------------|--------------|
| 1 | [493. Reverse Pairs](https://leetcode.com/problems/reverse-pairs/) | LeetCode | Hard | Modified merge sort: count pairs with a[i] > 2·a[j] before merging |
| 2 | [C - Swaps 2 (ARC120 C)](https://atcoder.jp/contests/arc120/tasks/arc120_c) | AtCoder | ARC C | Transform A_i + i so the operation becomes a plain adjacent swap, then count inversions |
| 3 | [F - Sorting Color Balls (ABC261 F)](https://atcoder.jp/contests/abc261/tasks/abc261_f) | AtCoder | ABC F | Total inversions minus same-colour inversions |
| 4 | [1585D - Yet Another Sorting Problem](https://codeforces.com/problemset/problem/1585/D) | Codeforces | 1900 | 3-cycles preserve permutation parity; answer depends on inversion parity and duplicates |
| 5 | [1505. Minimum Possible Integer After at Most K Adjacent Swaps On Digits](https://leetcode.com/problems/minimum-possible-integer-after-at-most-k-adjacent-swaps-on-digits/) | LeetCode | Hard | Greedy digit selection; BIT tracks how far each digit has shifted |
