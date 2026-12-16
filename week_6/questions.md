# Trees Problem Set (20 problems, 4 tiers)

Builds up from binary-tree recursion and traversals, to BST and LCA ideas, to subtree DP, and finally to rerooting and small-to-large merging on general trees.

---

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Tree idea |
|---|---------|----------|------------|-----------|
| 1 | [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | LeetCode | Easy | Height = 1 + max(left, right); recursive and BFS versions |
| 2 | [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | LeetCode | Easy | Swap children at every node (pre- or post-order) |
| 3 | [101. Symmetric Tree](https://leetcode.com/problems/symmetric-tree/) | LeetCode | Easy | Mirror recursion on two nodes at once |
| 4 | [Tree: Height of a Binary Tree](https://www.hackerrank.com/challenges/tree-height-of-a-binary-tree/problem) | HackerRank | Easy | Height defined by edges, not nodes; watch the off-by-one |
| 5 | [1843C - Sum in Binary Tree](https://codeforces.com/problemset/problem/1843/C) | Codeforces | 800 | Implicit heap-numbered tree: parent of v is v/2 |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Tree idea |
|---|---------|----------|------------|-----------|
| 1 | [102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | LeetCode | Medium | BFS with a queue, processing one level at a time |
| 2 | [98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | LeetCode | Medium | Pass (low, high) bounds down, or check that the in-order traversal is increasing |
| 3 | [236. Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | LeetCode | Medium | Post-order: return whichever target was found in each subtree |
| 4 | [D - Ki (ABC138 D)](https://atcoder.jp/contests/abc138/tasks/abc138_d) | AtCoder | ABC D | Subtree additions: add at the root of each, then push sums down in one DFS |
| 5 | [1676G - White-Black Balanced Subtrees](https://codeforces.com/problemset/problem/1676/G) | Codeforces | 1300 | First subtree DP: count colours bottom-up from children |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Tree idea |
|---|---------|----------|------------|-----------|
| 1 | [105. Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | LeetCode | Medium | Preorder gives the root, inorder splits left/right; use an index map for O(n) |
| 2 | [437. Path Sum III](https://leetcode.com/problems/path-sum-iii/) | LeetCode | Medium | Prefix sums along the root-to-node path + hash map, undone on backtrack |
| 3 | [D - Collision (ABC209 D)](https://atcoder.jp/contests/abc209/tasks/abc209_d) | AtCoder | ABC D | Trees are bipartite: depth parity of u and v decides where they meet |
| 4 | [1336A - Linova and Kingdom](https://codeforces.com/problemset/problem/1336/A) | Codeforces | 1600 | Each node's value = depth − (subtree size − 1); sort and take the top k |
| 5 | [1324F - Maximum White Subtree](https://codeforces.com/problemset/problem/1324/F) | Codeforces | 1800 | First rerooting problem: a down DP, then an up pass gives the answer at every node |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Tree idea |
|---|---------|----------|------------|-----------|
| 1 | [124. Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | LeetCode | Hard | Return the best single-branch value upward; update the global best with paths that bend at this node |
| 2 | [297. Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) | LeetCode | Hard | Preorder with null markers; rebuild with a shared index or iterator |
| 3 | [F - Distance Sums 2 (ABC220 F)](https://atcoder.jp/contests/abc220/tasks/abc220_f) | AtCoder | ABC F | Sum of distances from every node: ans(child) = ans(parent) + N − 2·size(child) |
| 4 | [1294F - Three Paths on a Tree](https://codeforces.com/problemset/problem/1294/F) | Codeforces | 2000 | Take a diameter, then multi-source BFS from the diameter path for the third vertex |
| 5 | [1009F - Dominant Indices](https://codeforces.com/problemset/problem/1009/F) | Codeforces | 2300 | Depth-count arrays merged small-to-large (or long-path decomposition) |