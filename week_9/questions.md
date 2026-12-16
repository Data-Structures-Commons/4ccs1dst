# Search & Search Trees Problem Set

Builds up from binary search on sorted arrays and basic BST operations, to binary search on the answer and ordered sets used as balanced search trees, to interactive search, binary tries and parallel binary search.

---

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Search idea |
|---|---------|----------|------------|-------------|
| 1 | [704. Binary Search](https://leetcode.com/problems/binary-search/) | LeetCode | Easy | Textbook binary search; pin down the loop invariant and bounds |
| 2 | [35. Search Insert Position](https://leetcode.com/problems/search-insert-position/) | LeetCode | Easy | lower_bound: first index with a[i] ≥ target |
| 3 | [700. Search in a Binary Search Tree](https://leetcode.com/problems/search-in-a-binary-search-tree/) | LeetCode | Easy | Walk left/right by comparison, recursively and iteratively |
| 4 | [Binary Search Tree: Insertion](https://www.hackerrank.com/challenges/binary-search-tree-insertion/problem) | HackerRank | Easy | Insert by walking to a null child |
| 5 | [706B - Interesting drink](https://codeforces.com/problemset/problem/706/B) | Codeforces | 1100 | Sort once, then upper_bound per query |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Search idea |
|---|---------|----------|------------|-------------|
| 1 | [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | LeetCode | Medium | Decide which half is sorted, then discard the other |
| 2 | [230. Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | LeetCode | Medium | In-order traversal; follow-up: subtree sizes for order statistics |
| 3 | [450. Delete Node in a BST](https://leetcode.com/problems/delete-node-in-a-bst/) | LeetCode | Medium | Three cases; replace with the in-order successor |
| 4 | [C - Counting 2 (ABC231 C)](https://atcoder.jp/contests/abc231/tasks/abc231_c) | AtCoder | ABC C | Count ≥ x with lower_bound on a sorted array, O(log N) per query |
| 5 | [1201C - Maximum Median](https://codeforces.com/problemset/problem/1201/C) | Codeforces | ~1400 | First "binary search on the answer": is median ≥ m achievable with k ops? |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Search idea |
|---|---------|----------|------------|-------------|
| 1 | [410. Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/) | LeetCode | Hard | Binary search the max part sum + greedy feasibility check |
| 2 | [220. Contains Duplicate III](https://leetcode.com/problems/contains-duplicate-iii/) | LeetCode | Hard | Sliding window kept in an ordered set; ceiling/floor lookup (or bucketing) |
| 3 | [D - Range Count Query (ABC248 D)](https://atcoder.jp/contests/abc248/tasks/abc248_d) | AtCoder | ABC D | Sorted index list per value; lower_bound(L) and upper_bound(R) |
| 4 | [1486C1 - Guessing the Greatest (easy version)](https://codeforces.com/problemset/problem/1486/C1) | Codeforces | ~1600 | Interactive binary search on which side the maximum lies |
| 5 | [706D - Vasiliy's Multiset](https://codeforces.com/problemset/problem/706/D) | Codeforces | 1800 | Binary trie as a search tree: greedy bit-by-bit descent for max XOR, with counts for deletion |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Search idea |
|---|---------|----------|------------|-------------|
| 1 | [315. Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | LeetCode | Hard | Order-statistics search tree (BST with subtree sizes) or a BIT over compressed values |
| 2 | [668. Kth Smallest Number in Multiplication Table](https://leetcode.com/problems/kth-smallest-number-in-multiplication-table/) | LeetCode | Hard | Binary search on the value; count entries ≤ x row by row in O(m) |
| 3 | [352. Data Stream as Disjoint Intervals](https://leetcode.com/problems/data-stream-as-disjoint-intervals/) | LeetCode | Hard | Ordered map of interval starts; merge with floor/ceiling neighbours on insert |
| 4 | [D - Stamp Rally (AGC002 D)](https://atcoder.jp/contests/agc002/tasks/agc002_d) | AtCoder | AGC D | Parallel binary search over edge-insertion time, each round checked with DSU |
| 5 | [1117C - Magic Ship](https://codeforces.com/problemset/problem/1117/C) | Codeforces | ~1900 | Binary search on days: wind displacement via prefix sums, check Manhattan distance ≤ days |