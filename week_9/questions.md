# Search & Search Trees Problem Set

Builds up from binary search on sorted arrays and basic BST operations, to binary search on the answer and ordered sets used as balanced search trees, to interactive search, binary tries and parallel binary search.

---

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Search idea |
|---|---------|----------|------------|-------------|
| 1 | [704. Binary Search](https://leetcode.com/problems/binary-search/) | LeetCode | Easy | Textbook binary search; pin down the loop invariant and bounds |
| 2 | [35. Search Insert Position](https://leetcode.com/problems/search-insert-position/) | LeetCode | Easy | lower_bound: first index with a[i] ≥ target |
| 3 | [278. First Bad Version](https://leetcode.com/problems/first-bad-version/) | LeetCode | Easy | First true of a monotone predicate; mid = lo + (hi - lo) / 2 to avoid overflow |
| 4 | [706B - Interesting drink](https://codeforces.com/problemset/problem/706/B) | Codeforces | 1100 | Sort once, then upper_bound per query |
| 5 | [C - Min Difference (ABC212 C)](https://atcoder.jp/contests/abc212/tasks/abc212_c) | AtCoder | ABC C | Sort B, lower_bound each a, then check both the found element and its predecessor |
| 6 | [978C - Letters](https://codeforces.com/problemset/problem/978/C) | Codeforces | 1000 | Prefix sums of dorm sizes, then lower_bound maps a global room number to (dorm, room) |
| 7 | [700. Search in a Binary Search Tree](https://leetcode.com/problems/search-in-a-binary-search-tree/) | LeetCode | Easy | Walk left/right by comparison, recursively and iteratively |
| 8 | [Binary Search Tree: Insertion](https://www.hackerrank.com/challenges/binary-search-tree-insertion/problem) | HackerRank | Easy | Insert by walking to a null child |
| 9 | [Binary Search Tree : Lowest Common Ancestor](https://www.hackerrank.com/challenges/binary-search-tree-lowest-common-ancestor/problem) | HackerRank | Easy | Walk down from the root; the first node whose value splits v1 and v2 is the LCA |
| 10 | [108. Convert Sorted Array to Binary Search Tree](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) | LeetCode | Easy | Middle element as root, recurse on each half for a height-balanced BST; pass index bounds, not slices |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Search idea |
|---|---------|----------|------------|-------------|
| 1 | [C - Counting 2 (ABC231 C)](https://atcoder.jp/contests/abc231/tasks/abc231_c) | AtCoder | ABC C | Count ≥ x with lower_bound on a sorted array, O(log N) per query |
| 2 | [D - Triangles (ABC143 D)](https://atcoder.jp/contests/abc143/tasks/abc143_d) | AtCoder | ABC D | Sort, fix the two shorter sticks, lower_bound(a+b) counts valid third sticks: O(N² log N) |
| 3 | [1742E - Scuza](https://codeforces.com/problemset/problem/1742/E) | Codeforces | ~1200 | Prefix maxima make the steps monotone; upper_bound(k) on them, then answer with the prefix sum |
| 4 | [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | LeetCode | Medium | Decide which half is sorted, then discard the other |
| 5 | [162. Find Peak Element](https://leetcode.com/problems/find-peak-element/) | LeetCode | Medium | Binary search on an unsorted array: compare mid with mid+1 and move toward the rising side |
| 6 | [230. Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | LeetCode | Medium | In-order traversal; follow-up: subtree sizes for order statistics |
| 7 | [173. Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator/) | LeetCode | Medium | Explicit stack of the left spine gives the in-order successor; amortised O(1) next(), O(h) memory |
| 8 | [450. Delete Node in a BST](https://leetcode.com/problems/delete-node-in-a-bst/) | LeetCode | Medium | Three cases; replace with the in-order successor |
| 9 | [Minimum Time Required](https://www.hackerrank.com/challenges/minimum-time-required/problem) | HackerRank | Medium | First "binary search on the answer": items by day d = Σ d // t_i; take hi from the fastest machine (overflow trap) |
| 10 | [1201C - Maximum Median](https://codeforces.com/problemset/problem/1201/C) | Codeforces | ~1400 | Binary search on the answer with a greedy check: is median ≥ m achievable with k ops? |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Search idea |
|---|---------|----------|------------|-------------|
| 1 | [D - Range Count Query (ABC248 D)](https://atcoder.jp/contests/abc248/tasks/abc248_d) | AtCoder | ABC D | Sorted index list per value; lower_bound(L) and upper_bound(R) |
| 2 | [1486C1 - Guessing the Greatest (easy version)](https://codeforces.com/problemset/problem/1486/C1) | Codeforces | ~1600 | Interactive binary search on which side the maximum lies |
| 3 | [410. Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/) | LeetCode | Hard | Binary search the max part sum + greedy feasibility check |
| 4 | [1843E - Tracking Segments](https://codeforces.com/problemset/problem/1843/E) | Codeforces | ~1600 | Binary search on the number of updates; check by rebuilding a 0/1 prefix-sum array and testing every segment |
| 5 | [99. Recover Binary Search Tree](https://leetcode.com/problems/recover-binary-search-tree/) | LeetCode | Medium | In-order should be sorted: find the one or two inversions and swap the culprits (follow-up: Morris, O(1) space) |
| 6 | [Self Balancing Tree](https://www.hackerrank.com/challenges/self-balancing-tree/problem) | HackerRank | Medium | AVL insert: update heights on the way up and fix LL/LR/RR/RL imbalances with rotations |
| 7 | [220. Contains Duplicate III](https://leetcode.com/problems/contains-duplicate-iii/) | LeetCode | Hard | Sliding window kept in an ordered set; ceiling/floor lookup (or bucketing) |
| 8 | [706D - Vasiliy's Multiset](https://codeforces.com/problemset/problem/706/D) | Codeforces | 1800 | Binary trie as a search tree: greedy bit-by-bit descent for max XOR, with counts for deletion |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Search idea |
|---|---------|----------|------------|-------------|
| 1 | [668. Kth Smallest Number in Multiplication Table](https://leetcode.com/problems/kth-smallest-number-in-multiplication-table/) | LeetCode | Hard | Binary search on the value; count entries ≤ x row by row in O(m) |
| 2 | [1117C - Magic Ship](https://codeforces.com/problemset/problem/1117/C) | Codeforces | ~1900 | Binary search on days: wind displacement via prefix sums, check Manhattan distance ≤ days |
| 3 | [352. Data Stream as Disjoint Intervals](https://leetcode.com/problems/data-stream-as-disjoint-intervals/) | LeetCode | Hard | Ordered map of interval starts; merge with floor/ceiling neighbours on insert |
| 4 | [315. Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | LeetCode | Hard | Order-statistics search tree (BST with subtree sizes) or a BIT over compressed values |
| 5 | [D - Stamp Rally (AGC002 D)](https://atcoder.jp/contests/agc002/tasks/agc002_d) | AtCoder | AGC D | Parallel binary search over edge-insertion time, each round checked with DSU |
