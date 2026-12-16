# Linked Lists Problem Set

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Linked-list idea |
|---|---------|----------|------------|------------------|
| 1 | [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | LeetCode | Easy | Pointer reversal, iterative and recursive |
| 2 | [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | LeetCode | Easy | Dummy head + splice the smaller node each step |
| 3 | [141. Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | LeetCode | Easy | Floyd's slow/fast pointers |
| 4 | [876. Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) | LeetCode | Easy | Slow/fast pointers to find the midpoint |
| 5 | [Find Merge Point of Two Lists](https://www.hackerrank.com/challenges/find-the-merge-point-of-two-joined-linked-lists/problem) | HackerRank | Easy | Length difference, or two pointers that swap heads |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Linked-list idea |
|---|---------|----------|------------|------------------|
| 1 | [2. Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) | LeetCode | Medium | Walk both lists with a carry, build the result list |
| 2 | [19. Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | LeetCode | Medium | Gap of n between two pointers, dummy head for edge cases |
| 3 | [142. Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/) | LeetCode | Medium | Floyd's algorithm + proof of where the cycle starts |
| 4 | [143. Reorder List](https://leetcode.com/problems/reorder-list/) | LeetCode | Medium | Find middle, reverse second half, interleave |
| 5 | [D - LR insertion (ABC237 D)](https://atcoder.jp/contests/abc237/tasks/abc237_d) | AtCoder | ABC D | Insert left/right of the last element; linked list or reversed deque |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Linked-list idea |
|---|---------|----------|------------|------------------|
| 1 | [146. LRU Cache](https://leetcode.com/problems/lru-cache/) | LeetCode | Medium | Doubly linked list + hash map for O(1) get/put |
| 2 | [138. Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/) | LeetCode | Medium | Interleave copies to get O(1) extra space |
| 3 | [148. Sort List](https://leetcode.com/problems/sort-list/) | LeetCode | Medium | Merge sort on a list (bottom-up for O(1) space) |
| 4 | [D - Play Train (ABC225 D)](https://atcoder.jp/contests/abc225/tasks/abc225_d) | AtCoder | ABC D | Couple/uncouple cars via prev/next arrays, print a whole train |
| 5 | [E - Insert or Erase (ABC344 E)](https://atcoder.jp/contests/abc344/tasks/abc344_e) | AtCoder | ABC E | Doubly linked list keyed by value (map/hash of prev/next) |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Linked-list idea |
|---|---------|----------|------------|------------------|
| 1 | [25. Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) | LeetCode | Hard | Reverse in blocks of k while stitching the boundaries correctly |
| 2 | [23. Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | LeetCode | Hard | Min-heap of heads, or divide-and-conquer merging |
| 3 | [460. LFU Cache](https://leetcode.com/problems/lfu-cache/) | LeetCode | Hard | One doubly linked list per frequency + min-frequency tracking |
| 4 | [1154E - Two Teams](https://codeforces.com/problemset/problem/1154/E) | Codeforces | ~1800 | Array-based doubly linked list to delete k neighbours each turn |
| 5 | [1922D - Berserk Monsters](https://codeforces.com/problemset/problem/1922/D) | Codeforces | ~1900 | Linked-list simulation; only re-check the neighbours of removed nodes |