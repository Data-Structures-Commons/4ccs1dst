# Analyzing Algorithms Problem Set

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Analysis idea |
|---|---------|----------|------------|---------------|
| 1 | [Running Time of Algorithms](https://www.hackerrank.com/challenges/runningtime/problem) | HackerRank | Easy | Count insertion-sort shifts; relate work done to how "unsorted" the input is |
| 2 | [B - Coins (ABC087 B)](https://atcoder.jp/contests/abc087/tasks/abc087_b) | AtCoder | ABC B | Estimate the loop count from the constraints and confirm brute force fits |
| 3 | [C - Average Length (ABC145 C)](https://atcoder.jp/contests/abc145/tasks/abc145_c) | AtCoder | ABC C | N ≤ 8, so all N! orders fit; estimate N!·N before enumerating them recursively |
| 4 | [C - Otoshidama (ABC085 C)](https://atcoder.jp/contests/abc085/tasks/abc085_c) | AtCoder | ABC C | Remove one loop variable by deriving it: O(N³) → O(N²) |
| 5 | [1328A - Divisibility Problem](https://codeforces.com/problemset/problem/1328/A) | Codeforces | ~800 | Replace the increment loop with (b − a mod b) mod b; multiply per-test cost by t to see why the loop TLEs |
| 6 | [1475A - Odd Divisor](https://codeforces.com/problemset/problem/1475/A) | Codeforces | ~900 | n ≤ 10¹⁴ makes √n trial division × t too slow; strip factors of 2 in O(log n) |
| 7 | [Repeated String](https://www.hackerrank.com/challenges/repeated-string/problem) | HackerRank | Easy | n up to 10¹² rules out building the string; count one copy and scale: O(\|s\|), not O(n) |
| 8 | [1. Two Sum](https://leetcode.com/problems/two-sum/) | LeetCode | Easy | O(n²) pair check → O(n) with a hash map |
| 9 | [268. Missing Number](https://leetcode.com/problems/missing-number/) | LeetCode | Easy | Compare a hash set (O(n) space) with Gauss sum / XOR (O(1) space), both O(n) time |
| 10 | [232. Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/) | LeetCode | Easy | First taste of amortised O(1): each element moves stacks at most once |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Analysis idea |
|---|---------|----------|------------|---------------|
| 1 | [C - Skill Up (ABC167 C)](https://atcoder.jp/contests/abc167/tasks/abc167_c) | AtCoder | ABC C | N ≤ 12: enumerate all 2^N book subsets; estimate 2^N·N·M ≈ 6·10⁵ before coding |
| 2 | [Time Complexity: Primality](https://www.hackerrank.com/challenges/ctci-big-o/problem) | HackerRank | Medium | Trial division only up to √n; justify O(√n) per query |
| 3 | [D - I hate Factorization (ABC166 D)](https://atcoder.jp/contests/abc166/tasks/abc166_d) | AtCoder | ABC D | Consecutive fifth powers grow fast, so \|A\|, \|B\| ≤ ~120; prove the search bound, then brute force |
| 4 | [1355A - Sequence with Digits](https://codeforces.com/problemset/problem/1355/A) | Codeforces | ~1200 | K up to 10¹⁶, but a 0 digit appears within ~1000 steps and the value freezes; bound the loop, then simulate |
| 5 | [204. Count Primes](https://leetcode.com/problems/count-primes/) | LeetCode | Medium | Sieve of Eratosthenes and why it is O(n log log n) |
| 6 | [D - Sum of Divisors (ABC172 D)](https://atcoder.jp/contests/abc172/tasks/abc172_d) | AtCoder | ABC D | Swap the loop order: the harmonic sum gives O(N log N), then an O(N) closed form |
| 7 | [1520D - Same Differences](https://codeforces.com/problemset/problem/1520/D) | Codeforces | ~1200 | Rewrite the condition as a_i − i = a_j − j, turning O(n²) pair counting into O(n) |
| 8 | [Sansa and XOR](https://www.hackerrank.com/challenges/sansa-and-xor/problem) | HackerRank | Medium | Element i lies in (i+1)(n−i) subarrays; use that count's parity instead of enumerating all O(n²) subarrays |
| 9 | [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | LeetCode | Medium | Two pointers: each pointer only moves forward, so O(n) total |
| 10 | [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | LeetCode | Medium | Compare O(n²) brute force, O(n log n) divide and conquer (solve T(n) = 2T(n/2) + O(n)) and O(n) Kadane |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Analysis idea |
|---|---------|----------|------------|---------------|
| 1 | [E - Fraction Floor Sum (ABC230 E)](https://atcoder.jp/contests/abc230/tasks/abc230_e) | AtCoder | ABC E | Only O(√N) distinct values of ⌊N/i⌋; group them into blocks |
| 2 | [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | LeetCode | Hard | Monotonic deque; amortised argument that each index is pushed and popped at most once |
| 3 | [84. Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | LeetCode | Hard | Monotonic stack; same amortised O(n) argument as #2 |
| 4 | [Insertion Sort Advanced Analysis](https://www.hackerrank.com/challenges/insertion-sort/problem) | HackerRank | Advanced | Shift count = inversion count; compute it in O(n log n) (BIT or merge sort) |
| 5 | [F - Programming Contest (ABC184 F)](https://atcoder.jp/contests/abc184/tasks/abc184_f) | AtCoder | ABC F | Meet in the middle: split 2^40 into two sorted 2^20 halves and combine with two pointers, O(2^(N/2)·N) |
| 6 | [1305C - Kuroni and Impossible Calculation](https://codeforces.com/problemset/problem/1305/C) | Codeforces | ~1600 | Pigeonhole: if n > m two values share a residue, so the product is 0; otherwise n ≤ m ≤ 1000 and O(n²) fits |
| 7 | [1554B - Cobb](https://codeforces.com/problemset/problem/1554/B) | Codeforces | ~1700 | Bound the answer to show only the last O(k) indices matter, cutting O(n²) to O(nk) |
| 8 | [898. Bitwise ORs of Subarrays](https://leetcode.com/problems/bitwise-ors-of-subarrays/) | LeetCode | Medium | ORs of subarrays ending at i only gain bits, so at most ~30 are distinct: O(n log A), not O(n²) |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Analysis idea |
|---|---------|----------|------------|---------------|
| 1 | [4. Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) | LeetCode | Hard | Needs O(log(m+n)): binary search on the partition, not a merge |
| 2 | [1207F - Remainder Problem](https://codeforces.com/problemset/problem/1207/F) | Codeforces | ~2100 | Square-root threshold: precompute for small moduli, brute force large ones; balance the two costs |
| 3 | [86D - Powerful array](https://codeforces.com/problemset/problem/86/D) | Codeforces | ~2200 | Mo's algorithm; prove O((n + q)√n) pointer movement from the query ordering |
| 4 | [600E - Lomsat gelral](https://codeforces.com/problemset/problem/600/E) | Codeforces | ~2300 | Small-to-large / DSU on tree: each element moves O(log n) times |
| 5 | [13E - Holes](https://codeforces.com/problemset/problem/13/E) | Codeforces | ~2700 | Sqrt decomposition with updates; trade query cost against update cost |
