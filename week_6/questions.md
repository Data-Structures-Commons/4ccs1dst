# Trees Problem Set

Builds up from binary-tree recursion and traversals, to BST and LCA ideas, to subtree DP, and finally to rerooting and small-to-large merging on general trees.

---

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Tree idea |
|---|---------|----------|------------|-----------|
| 1 | [Tree: Preorder Traversal](https://www.hackerrank.com/challenges/tree-preorder-traversal/problem) | HackerRank | Easy | Visit, then left, then right; move one line to get in-order or post-order, then redo it with an explicit stack |
| 2 | [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | LeetCode | Easy | Height = 1 + max(left, right); recursive and BFS versions |
| 3 | [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | LeetCode | Easy | Swap children at every node (pre- or post-order) |
| 4 | [101. Symmetric Tree](https://leetcode.com/problems/symmetric-tree/) | LeetCode | Easy | Mirror recursion on two nodes at once |
| 5 | [112. Path Sum](https://leetcode.com/problems/path-sum/) | LeetCode | Easy | Pass the remaining sum down and check only at a leaf; a node with one child is not a leaf |
| 6 | [Tree : Top View](https://www.hackerrank.com/challenges/tree-top-view/problem) | HackerRank | Easy | BFS carrying a horizontal column; keep the first node seen per column (a plain DFS gets the wrong node) |
| 7 | [543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) | LeetCode | Easy | Return height upward, update a global best with left + right; the path need not pass through the root (count edges) |
| 8 | [1843C - Sum in Binary Tree](https://codeforces.com/problemset/problem/1843/C) | Codeforces | 800 | Implicit heap-numbered tree: parent of v is v/2 |
| 9 | [115A - Party](https://codeforces.com/problemset/problem/115/A) | Codeforces | 900 | Forest given as a parent array (−1 = root); answer = maximum depth over all roots |
| 10 | [1905B - Begginer's Zelda](https://codeforces.com/problemset/problem/1905/B) | Codeforces | 1100 | Unrooted tree from an edge list: count degree-1 leaves; each operation removes at most two, so the answer is ceil(leaves/2) |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Tree idea |
|---|---------|----------|------------|-----------|
| 1 | [102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | LeetCode | Medium | BFS with a queue, processing one level at a time |
| 2 | [Swap Nodes [Algo]](https://www.hackerrank.com/challenges/swap-nodes-algo/problem) | HackerRank | Medium | Build the tree from index pairs, swap children at every depth that is a multiple of k, print the in-order (iterative avoids recursion limits) |
| 3 | [98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | LeetCode | Medium | Pass (low, high) bounds down, or check that the in-order traversal is increasing |
| 4 | [236. Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | LeetCode | Medium | Post-order: return whichever target was found in each subtree |
| 5 | [863. All Nodes Distance K in Binary Tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/) | LeetCode | Medium | Record parent pointers in one DFS (values are unique in 0..500, so plain arrays work), then BFS outward from the target, going up as well as down |
| 6 | [D - Takahashi Tour (ABC213 D)](https://atcoder.jp/contests/abc213/tasks/abc213_d) | AtCoder | ABC D | Euler tour on an adjacency list: sort neighbours, print a vertex on entry and again after each child returns |
| 7 | [D - Ki (ABC138 D)](https://atcoder.jp/contests/abc138/tasks/abc138_d) | AtCoder | ABC D | Subtree additions: add at the root of each, then push sums down in one DFS |
| 8 | [1676G - White-Black Balanced Subtrees](https://codeforces.com/problemset/problem/1676/G) | Codeforces | 1300 | First counting subtree DP: count colours bottom-up from children |
| 9 | [Cut the Tree](https://www.hackerrank.com/challenges/cut-the-tree/problem) | HackerRank | Medium | Subtree sums in one DFS; cutting the edge above v leaves \|total − 2·sub(v)\| |
| 10 | [580C - Kefa and Park](https://codeforces.com/problemset/problem/580/C) | Codeforces | 1500 | DFS carrying the current run of consecutive cats (reset on a cat-free vertex, prune when > m); the root is never a leaf |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Tree idea |
|---|---------|----------|------------|-----------|
| 1 | [105. Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | LeetCode | Medium | Preorder gives the root, inorder splits left/right; use an index map for O(n) |
| 2 | [437. Path Sum III](https://leetcode.com/problems/path-sum-iii/) | LeetCode | Medium | Prefix sums along the root-to-node path + hash map, undone on backtrack |
| 3 | [337. House Robber III](https://leetcode.com/problems/house-robber-iii/) | LeetCode | Medium | Return a (rob, skip) pair from each node; the naive grandchildren recursion is exponential |
| 4 | [D - Collision (ABC209 D)](https://atcoder.jp/contests/abc209/tasks/abc209_d) | AtCoder | ABC D | Trees are bipartite: depth parity of u and v decides where they meet |
| 5 | [E - Tree and Hamilton Path 2 (ABC361 E)](https://atcoder.jp/contests/abc361/tasks/abc361_e) | AtCoder | ABC E | Every edge is walked twice except those on the final path: 2·Σw − weighted diameter, found with two DFS passes |
| 6 | [1006E - Military Problem](https://codeforces.com/problemset/problem/1006/E) | Codeforces | 1600 | Preorder with children sorted by index: u's subtree is the block [tin(u), tin(u)+size(u)); answer order[tin(u)+k−1] if k ≤ size(u) |
| 7 | [1336A - Linova and Kingdom](https://codeforces.com/problemset/problem/1336/A) | Codeforces | 1600 | Each node's value = depth − (subtree size − 1); sort and take the top k |
| 8 | [1324F - Maximum White Subtree](https://codeforces.com/problemset/problem/1324/F) | Codeforces | 1800 | First rerooting problem: a down DP, then an up pass gives the answer at every node |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Tree idea |
|---|---------|----------|------------|-----------|
| 1 | [297. Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) | LeetCode | Hard | Preorder with null markers; rebuild with a shared index or iterator |
| 2 | [124. Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | LeetCode | Hard | Return the best single-branch value upward; update the global best with paths that bend at this node |
| 3 | [F - Distance Sums 2 (ABC220 F)](https://atcoder.jp/contests/abc220/tasks/abc220_f) | AtCoder | ABC F | Sum of distances from every node: ans(child) = ans(parent) + N − 2·size(child) |
| 4 | [1294F - Three Paths on a Tree](https://codeforces.com/problemset/problem/1294/F) | Codeforces | 2000 | Take a diameter, then multi-source BFS from the diameter path for the third vertex |
| 5 | [1009F - Dominant Indices](https://codeforces.com/problemset/problem/1009/F) | Codeforces | 2300 | Depth-count arrays merged small-to-large (or long-path decomposition) |
