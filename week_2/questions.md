# Linked Lists Problem Set

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Linked-list idea |
|---|---------|----------|------------|------------------|
| 1 | [Insert a node at a specific position in a linked list](https://www.hackerrank.com/challenges/insert-a-node-at-a-specific-position-in-a-linked-list/problem) | HackerRank | Easy | Walk to node position-1 and relink; inserting at position 0 changes the head |
| 2 | [203. Remove Linked List Elements](https://leetcode.com/problems/remove-linked-list-elements/) | LeetCode | Easy | Dummy head so deleting the head is not a special case; don't advance after an unlink |
| 3 | [Inserting a Node Into a Sorted Doubly Linked List](https://www.hackerrank.com/challenges/insert-a-node-into-a-sorted-doubly-linked-list/problem) | HackerRank | Easy | Find the slot, then fix all four prev/next links; watch insert-at-head and insert-at-tail |
| 4 | [C - Lining Up 2 (ABC337 C)](https://atcoder.jp/contests/abc337/tasks/abc337_c) | AtCoder | ABC C | Invert "who is in front" into next[] pointers, then walk from the head (A_i = -1) |
| 5 | [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | LeetCode | Easy | Pointer reversal, iterative and recursive |
| 6 | [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | LeetCode | Easy | Dummy head + splice the smaller node each step |
| 7 | [876. Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) | LeetCode | Easy | Slow/fast pointers to find the midpoint |
| 8 | [141. Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | LeetCode | Easy | Floyd's slow/fast pointers |
| 9 | [Find Merge Point of Two Lists](https://www.hackerrank.com/challenges/find-the-merge-point-of-two-joined-linked-lists/problem) | HackerRank | Easy | Length difference, or two pointers that swap heads |
| 10 | [234. Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/) | LeetCode | Easy | Find the middle, reverse the second half, compare (O(1) space) |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Linked-list idea |
|---|---------|----------|------------|------------------|
| 1 | [2. Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) | LeetCode | Medium | Walk both lists with a carry, build the result list |
| 2 | [19. Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | LeetCode | Medium | Gap of n between two pointers, dummy head for edge cases |
| 3 | [82. Remove Duplicates from Sorted List II](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/) | LeetCode | Medium | Delete every value that repeats; the predecessor only moves past survivors, dummy head because the head may vanish |
| 4 | [86. Partition List](https://leetcode.com/problems/partition-list/) | LeetCode | Medium | Two dummy-headed chains (< x and >= x), then join; null the last tail or you create a cycle |
| 5 | [92. Reverse Linked List II](https://leetcode.com/problems/reverse-linked-list-ii/) | LeetCode | Medium | Reverse only positions left..right in one pass, then stitch both boundaries (dummy head for left = 1) |
| 6 | [143. Reorder List](https://leetcode.com/problems/reorder-list/) | LeetCode | Medium | Find middle, reverse second half, interleave |
| 7 | [142. Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/) | LeetCode | Medium | Floyd's algorithm + proof of where the cycle starts |
| 8 | [792B - Counting-out Rhyme](https://codeforces.com/problemset/problem/792/B) | Codeforces | ~1300 | Josephus-style deletion from a circular list; reduce each a_i mod the current size first (a_i up to 1e9) |
| 9 | [D - LR insertion (ABC237 D)](https://atcoder.jp/contests/abc237/tasks/abc237_d) | AtCoder | ABC D | Insert left/right of the last element; linked list or reversed deque |
| 10 | [D - Card Pile Query (ABC455 D)](https://atcoder.jp/contests/abc455/tasks/abc455_d) | AtCoder | ABC D | below/above arrays: splice card C and everything above it onto P in O(1), then walk up from each bottom card to count |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Linked-list idea |
|---|---------|----------|------------|------------------|
| 1 | [148. Sort List](https://leetcode.com/problems/sort-list/) | LeetCode | Medium | Merge sort on a list (bottom-up for O(1) space) |
| 2 | [138. Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/) | LeetCode | Medium | Interleave copies to get O(1) extra space |
| 3 | [847A - Union of Doubly Linked Lists](https://codeforces.com/problemset/problem/847/A) | Codeforces | ~1500 | Lists given as l[i]/r[i] arrays: find each head (l = 0), walk to its tail, link it to the next list's head in both directions |
| 4 | [D - Play Train (ABC225 D)](https://atcoder.jp/contests/abc225/tasks/abc225_d) | AtCoder | ABC D | Couple/uncouple cars via prev/next arrays, print a whole train |
| 5 | [E - Insert or Erase (ABC344 E)](https://atcoder.jp/contests/abc344/tasks/abc344_e) | AtCoder | ABC E | Doubly linked list keyed by value (map/hash of prev/next) |
| 6 | [146. LRU Cache](https://leetcode.com/problems/lru-cache/) | LeetCode | Medium | Doubly linked list + hash map for O(1) get/put |
| 7 | [430. Flatten a Multilevel Doubly Linked List](https://leetcode.com/problems/flatten-a-multilevel-doubly-linked-list/) | LeetCode | Medium | Recursively flatten each child list, return its tail, splice it between node and node.next; fix prev and clear child |
| 8 | [2296. Design a Text Editor](https://leetcode.com/problems/design-a-text-editor/) | LeetCode | Hard | Doubly linked list of characters with a cursor node; O(k) insert/delete/move, return the last 10 chars left of the cursor |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Linked-list idea |
|---|---------|----------|------------|------------------|
| 1 | [23. Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | LeetCode | Hard | Min-heap of heads, or divide-and-conquer merging |
| 2 | [25. Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) | LeetCode | Hard | Reverse in blocks of k while stitching the boundaries correctly |
| 3 | [460. LFU Cache](https://leetcode.com/problems/lfu-cache/) | LeetCode | Hard | One doubly linked list per frequency + min-frequency tracking |
| 4 | [1154E - Two Teams](https://codeforces.com/problemset/problem/1154/E) | Codeforces | ~1800 | Array-based doubly linked list to delete k neighbours each turn |
| 5 | [1922D - Berserk Monsters](https://codeforces.com/problemset/problem/1922/D) | Codeforces | ~1900 | Linked-list simulation; only re-check the neighbours of removed nodes |
