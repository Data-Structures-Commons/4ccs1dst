# Analyzing Algorithms Problem Set

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Analysis idea |
|---|---------|----------|------------|---------------|
| 1 | [Running Time of Algorithms](https://www.hackerrank.com/challenges/runningtime/problem) | HackerRank | Easy | Count insertion-sort shifts; relate work done to how "unsorted" the input is |
| 2 | [1. Two Sum](https://leetcode.com/problems/two-sum/) | LeetCode | Easy | O(n²) pair check → O(n) with a hash map |
| 3 | [232. Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/) | LeetCode | Easy | First taste of amortised O(1): each element moves stacks at most once |
| 4 | [B - Coins (ABC087 B)](https://atcoder.jp/contests/abc087/tasks/abc087_b) | AtCoder | ABC B | Estimate the loop count from the constraints and confirm brute force fits |
| 5 | [C - Otoshidama (ABC085 C)](https://atcoder.jp/contests/abc085/tasks/abc085_c) | AtCoder | ABC C | Remove one loop variable by deriving it: O(N³) → O(N²) |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Analysis idea |
|---|---------|----------|------------|---------------|
| 1 | [Time Complexity: Primality](https://www.hackerrank.com/challenges/ctci-big-o/problem) | HackerRank | Medium | Trial division only up to √n; justify O(√n) per query |
| 2 | [204. Count Primes](https://leetcode.com/problems/count-primes/) | LeetCode | Medium | Sieve of Eratosthenes and why it is O(n log log n) |
| 3 | [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | LeetCode | Medium | Two pointers: each pointer only moves forward, so O(n) total |
| 4 | [D - Sum of Divisors (ABC172 D)](https://atcoder.jp/contests/abc172/tasks/abc172_d) | AtCoder | ABC D | Swap the loop order: the harmonic sum gives O(N log N), then an O(N) closed form |
| 5 | [1520D - Same Differences](https://codeforces.com/problemset/problem/1520/D) | Codeforces | ~1200 | Rewrite the condition as a_i − i = a_j − j, turning O(n²) pair counting into O(n) |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Analysis idea |
|---|---------|----------|------------|---------------|
| 1 | [Insertion Sort Advanced Analysis](https://www.hackerrank.com/challenges/insertion-sort/problem) | HackerRank | Advanced | Shift count = inversion count; compute it in O(n log n) (BIT or merge sort) |
| 2 | [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | LeetCode | Hard | Monotonic deque; amortised argument that each index is pushed and popped at most once |
| 3 | [84. Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | LeetCode | Hard | Monotonic stack; same amortised O(n) argument as #2 |
| 4 | [E - Fraction Floor Sum (ABC230 E)](https://atcoder.jp/contests/abc230/tasks/abc230_e) | AtCoder | ABC E | Only O(√N) distinct values of ⌊N/i⌋; group them into blocks |
| 5 | [1554B - Cobb](https://codeforces.com/problemset/problem/1554/B) | Codeforces | ~1700 | Bound the answer to show only the last O(k) indices matter, cutting O(n²) to O(nk) |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Analysis idea |
|---|---------|----------|------------|---------------|
| 1 | [4. Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) | LeetCode | Hard | Needs O(log(m+n)): binary search on the partition, not a merge |
| 2 | [1207F - Remainder Problem](https://codeforces.com/problemset/problem/1207/F) | Codeforces | ~2100 | Square-root threshold: precompute for small moduli, brute force large ones; balance the two costs |
| 3 | [86D - Powerful array](https://codeforces.com/problemset/problem/86/D) | Codeforces | ~2200 | Mo's algorithm; prove O((n + q)√n) pointer movement from the query ordering |
| 4 | [600E - Lomsat gelral](https://codeforces.com/problemset/problem/600/E) | Codeforces | ~2300 | Small-to-large / DSU on tree: each element moves O(log n) times |
| 5 | [13E - Holes](https://codeforces.com/problemset/problem/13/E) | Codeforces | ~2700 | Sqrt decomposition with updates; trade query cost against update cost |