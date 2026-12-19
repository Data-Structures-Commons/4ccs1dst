# Priority Queues & Heaps Problem Set

Builds up from basic heap operations, to top-k and scheduling simulations, to two-heap and "regret" greedy techniques (take the best now, swap out a worse choice later).

---

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Heap idea |
|---|---------|----------|------------|-----------|
| 1 | [1046. Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) | LeetCode | Easy | Max-heap simulation: pop two, push the difference |
| 2 | [2558. Take Gifts From the Richest Pile](https://leetcode.com/problems/take-gifts-from-the-richest-pile/) | LeetCode | Easy | Repeated pop-max, update, push |
| 3 | [506. Relative Ranks](https://leetcode.com/problems/relative-ranks/) | LeetCode | Easy | Pop a max-heap of (score, index) n times; the pop order is the ranking (heapsort in miniature) |
| 4 | [703. Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) | LeetCode | Easy | Min-heap of size k; the top is the answer |
| 5 | [1337. The K Weakest Rows in a Matrix](https://leetcode.com/problems/the-k-weakest-rows-in-a-matrix/) | LeetCode | Easy | Size-k heap of (soldier count, row index) tuples; tuple order breaks ties by index |
| 6 | [2231. Largest Number After Digit Swaps by Parity](https://leetcode.com/problems/largest-number-after-digit-swaps-by-parity/) | LeetCode | Easy | One max-heap per parity; refill each digit position from the heap matching its parity |
| 7 | [Jesse and Cookies](https://www.hackerrank.com/challenges/jesse-and-cookies/problem) | HackerRank | Easy | Combine the two smallest until all values reach k (Huffman-style) |
| 8 | [QHEAP1](https://www.hackerrank.com/challenges/qheap1/problem) | HackerRank | Easy | Insert / delete arbitrary value / get min; lazy deletion or write your own heap |
| 9 | [D - Bank (ABC294 D)](https://atcoder.jp/contests/abc294/tasks/abc294_d) | AtCoder | ABC D | Min-heap of people called but not yet served; lazily pop served people off the top |
| 10 | [1800C2 - Powering the Hero (hard version)](https://codeforces.com/problemset/problem/1800/C2) | Codeforces | ~1100 | Push bonus cards into a max-heap as you pass them; each hero pops the best bonus seen so far |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Heap idea |
|---|---------|----------|------------|-----------|
| 1 | [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | LeetCode | Medium | Size-k heap O(n log k) vs quickselect; compare the two |
| 2 | [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | LeetCode | Medium | Count with a hash map, then heap by frequency |
| 3 | [D - Powerful Discount Tickets (ABC141 D)](https://atcoder.jp/contests/abc141/tasks/abc141_d) | AtCoder | ABC D | Always halve the current most expensive item: pop max, halve, push |
| 4 | [1792. Maximum Average Pass Ratio](https://leetcode.com/problems/maximum-average-pass-ratio/) | LeetCode | Medium | Key the max-heap by the marginal gain of one extra student, not by the ratio itself (trap); recompute the gain and push back |
| 5 | [D - Querying Multiset (ABC212 D)](https://atcoder.jp/contests/abc212/tasks/abc212_d) | AtCoder | ABC D | "Add X to all" becomes a global offset: push x − offset, add the offset back on pop |
| 6 | [373. Find K Pairs with Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/) | LeetCode | Medium | Frontier expansion: seed (i, 0) for each i, pop the smallest pair, push its successor (i, j+1) |
| 7 | [1515C - Phoenix and Towers](https://codeforces.com/problemset/problem/1515/C) | Codeforces | ~1400 | Give each block to the currently shortest tower (min-heap of (height, tower id)); argue why the gap stays at most x |
| 8 | [1834. Single-Threaded CPU](https://leetcode.com/problems/single-threaded-cpu/) | LeetCode | Medium | Event simulation: sort by arrival time, heap of available tasks by (duration, index) |
| 9 | [1942. The Number of the Smallest Unoccupied Chair](https://leetcode.com/problems/the-number-of-the-smallest-unoccupied-chair/) | LeetCode | Medium | Two heaps: free chairs by number, occupied chairs by (leave time, chair); release everyone who has left before seating each arrival |
| 10 | [1353D - Constructing the Array](https://codeforces.com/problemset/problem/1353/D) | Codeforces | ~1600 | Heap of segments ordered by (−length, left end) |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Heap idea |
|---|---------|----------|------------|-----------|
| 1 | [E - Sorting Queries (ABC217 E)](https://atcoder.jp/contests/abc217/tasks/abc217_e) | AtCoder | ABC E | "Sort" moves the queue into a min-heap; pop from the heap first, then the queue |
| 2 | [295. Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | LeetCode | Hard | Two heaps (max-heap lower half, min-heap upper half), kept balanced |
| 3 | [Minimum Average Waiting Time](https://www.hackerrank.com/challenges/minimum-average-waiting-time/problem) | HackerRank | Hard | Shortest-job-first: heap of arrived orders keyed by cooking time |
| 4 | [D - Printing Machine (ABC325 D)](https://atcoder.jp/contests/abc325/tasks/abc325_d) | AtCoder | ABC D | Earliest deadline first: sort by entry time, min-heap of leave times, drop expired ones, print the soonest-leaving; jump the clock forward when the heap is empty |
| 5 | [502. IPO](https://leetcode.com/problems/ipo/) | LeetCode | Hard | Projects sorted by capital feed a max-heap of profits as w grows; pop the best k times (unlock, then pick) |
| 6 | [1140C - Playlist](https://codeforces.com/problemset/problem/1140/C) | Codeforces | ~1600 | Sort by beauty descending; keep the k longest lengths in a size-k min-heap with a running sum; answer = max(sum × current beauty) |
| 7 | [1642. Furthest Building You Can Reach](https://leetcode.com/problems/furthest-building-you-can-reach/) | LeetCode | Medium | First regret greedy: use ladders on the k largest climbs (min-heap of climbs) |
| 8 | [1526C2 - Potions (Hard Version)](https://codeforces.com/problemset/problem/1526/C2) | Codeforces | ~1600 | Drink everything; when health drops below 0, undo the most negative potion (min-heap) |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Heap idea |
|---|---------|----------|------------|-----------|
| 1 | [871. Minimum Number of Refueling Stops](https://leetcode.com/problems/minimum-number-of-refueling-stops/) | LeetCode | Hard | Pass stations, keep their fuel in a max-heap, refuel retroactively only when stuck |
| 2 | [407. Trapping Rain Water II](https://leetcode.com/problems/trapping-rain-water-ii/) | LeetCode | Hard | Min-heap flood fill inwards from the boundary (Dijkstra-like) |
| 3 | [F - Ignore Operations (ABC249 F)](https://atcoder.jp/contests/abc249/tasks/abc249_f) | AtCoder | ABC F | Fix the last kept assignment, scanning backwards; a heap tracks the most negative additions to skip |
| 4 | [3D - Least Cost Bracket Sequence](https://codeforces.com/problemset/problem/3/D) | Codeforces | 2600 | Set every `?` to `)`; when the balance goes negative, flip the cheapest earlier `?` (heap of cost differences) |
| 5 | [865D - Buy Low Sell High](https://codeforces.com/problemset/problem/865/D) | Codeforces | ~2400 | Classic regret heap: sell against the cheapest past price, then push the price back to allow "undoing" |
