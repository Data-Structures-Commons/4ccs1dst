# Priority Queues & Heaps Problem Set (20 problems, 4 tiers)

Builds up from basic heap operations, to top-k and scheduling simulations, to two-heap and "regret" greedy techniques (take the best now, swap out a worse choice later).

---

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Heap idea |
|---|---------|----------|------------|-----------|
| 1 | [1046. Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) | LeetCode | Easy | Max-heap simulation: pop two, push the difference |
| 2 | [703. Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) | LeetCode | Easy | Min-heap of size k; the top is the answer |
| 3 | [2558. Take Gifts From the Richest Pile](https://leetcode.com/problems/take-gifts-from-the-richest-pile/) | LeetCode | Easy | Repeated pop-max, update, push |
| 4 | [QHEAP1](https://www.hackerrank.com/challenges/qheap1/problem) | HackerRank | Easy | Insert / delete arbitrary value / get min; lazy deletion or write your own heap |
| 5 | [Jesse and Cookies](https://www.hackerrank.com/challenges/jesse-and-cookies/problem) | HackerRank | Easy | Combine the two smallest until all values reach k (Huffman-style) |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Heap idea |
|---|---------|----------|------------|-----------|
| 1 | [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | LeetCode | Medium | Size-k heap O(n log k) vs quickselect; compare the two |
| 2 | [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | LeetCode | Medium | Count with a hash map, then heap by frequency |
| 3 | [1834. Single-Threaded CPU](https://leetcode.com/problems/single-threaded-cpu/) | LeetCode | Medium | Event simulation: sort by arrival time, heap of available tasks by (duration, index) |
| 4 | [D - Powerful Discount Tickets (ABC141 D)](https://atcoder.jp/contests/abc141/tasks/abc141_d) | AtCoder | ABC D | Always halve the current most expensive item: pop max, halve, push |
| 5 | [1353D - Constructing the Array](https://codeforces.com/problemset/problem/1353/D) | Codeforces | ~1600 | Heap of segments ordered by (−length, left end) |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Heap idea |
|---|---------|----------|------------|-----------|
| 1 | [1642. Furthest Building You Can Reach](https://leetcode.com/problems/furthest-building-you-can-reach/) | LeetCode | Medium | First regret greedy: use ladders on the k largest climbs (min-heap of climbs) |
| 2 | [295. Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | LeetCode | Hard | Two heaps (max-heap lower half, min-heap upper half), kept balanced |
| 3 | [E - Sorting Queries (ABC217 E)](https://atcoder.jp/contests/abc217/tasks/abc217_e) | AtCoder | ABC E | "Sort" moves the queue into a min-heap; pop from the heap first, then the queue |
| 4 | [Minimum Average Waiting Time](https://www.hackerrank.com/challenges/minimum-average-waiting-time/problem) | HackerRank | Hard | Shortest-job-first: heap of arrived orders keyed by cooking time |
| 5 | [1526C2 - Potions (Hard Version)](https://codeforces.com/problemset/problem/1526/C2) | Codeforces | ~1600 | Drink everything; when health drops below 0, undo the most negative potion (min-heap) |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Heap idea |
|---|---------|----------|------------|-----------|
| 1 | [871. Minimum Number of Refueling Stops](https://leetcode.com/problems/minimum-number-of-refueling-stops/) | LeetCode | Hard | Pass stations, keep their fuel in a max-heap, refuel retroactively only when stuck |
| 2 | [407. Trapping Rain Water II](https://leetcode.com/problems/trapping-rain-water-ii/) | LeetCode | Hard | Min-heap flood fill inwards from the boundary (Dijkstra-like) |
| 3 | [F - Ignore Operations (ABC249 F)](https://atcoder.jp/contests/abc249/tasks/abc249_f) | AtCoder | ABC F | Fix the last kept assignment, scanning backwards; a heap tracks the most negative additions to skip |
| 4 | [865D - Buy Low Sell High](https://codeforces.com/problemset/problem/865/D) | Codeforces | ~2400 | Classic regret heap: sell against the cheapest past price, then push the price back to allow "undoing" |
| 5 | [3D - Least Cost Bracket Sequence](https://codeforces.com/problemset/problem/3/D) | Codeforces | 2600 | Set every `?` to `)`; when the balance goes negative, flip the cheapest earlier `?` (heap of cost differences) |