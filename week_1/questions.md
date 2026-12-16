# Recursion Problem Set

---

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Recursion idea |
|---|---------|----------|------------|----------------|
| 1 | [509. Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) | LeetCode | Easy | Base cases + two-branch recurrence (then memoise) |
| 2 | [A - A Recursive Function (ABC273 A)](https://atcoder.jp/contests/abc273/tasks/abc273_a) | AtCoder | ABC A | Implement a recursive definition directly (factorial) |
| 3 | [Recursion: Fibonacci Numbers](https://www.hackerrank.com/challenges/ctci-fibonacci-numbers/problem) | HackerRank | Easy | Fill in a recursive function body |
| 4 | [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | LeetCode | Easy | Recurse on the smaller head, link the rest |
| 5 | [C - 1 2 1 3 1 2 1 (ABC247 C)](https://atcoder.jp/contests/abc247/tasks/abc247_c) | AtCoder | ABC C | S(n) = S(n-1) + n + S(n-1) |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Recursion idea |
|---|---------|----------|------------|----------------|
| 1 | [50. Pow(x, n)](https://leetcode.com/problems/powx-n/) | LeetCode | Medium | Fast exponentiation, halving the exponent |
| 2 | [779. K-th Symbol in Grammar](https://leetcode.com/problems/k-th-symbol-in-grammar/) | LeetCode | Medium | Relate position k in row n to its parent in row n-1 |
| 3 | [Recursive Digit Sum](https://www.hackerrank.com/challenges/recursive-digit-sum/problem) | HackerRank | Medium | Reduce digit sum recursively (watch the huge input) |
| 4 | [D - Yet Another Recursive Function (ABC275 D)](https://atcoder.jp/contests/abc275/tasks/abc275_d) | AtCoder | ABC D | f(n) = f(n/2) + f(n/3) with memoisation, n up to 10^18 |
| 5 | [1490D - Permutation Transformation](https://codeforces.com/problemset/problem/1490/D) | Codeforces | ~1200 | Build a tree by splitting at the maximum, recurse left/right |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Recursion idea |
|---|---------|----------|------------|----------------|
| 1 | [241. Different Ways to Add Parentheses](https://leetcode.com/problems/different-ways-to-add-parentheses/) | LeetCode | Medium | Split at every operator, combine sub-results |
| 2 | [The Power Sum](https://www.hackerrank.com/challenges/the-power-sum/problem) | HackerRank | Medium | Include/exclude each base, recursive counting |
| 3 | [D - Christmas (ABC115 D)](https://atcoder.jp/contests/abc115/tasks/abc115_d) | AtCoder | ABC D (400 pts) | Level-L burger: count patties in the first X layers recursively |
| 4 | [1385D - a-Good String](https://codeforces.com/problemset/problem/1385/D) | Codeforces | ~1500 | Try both halves at each level, take the cheaper |
| 5 | [559B - Equivalent Strings](https://codeforces.com/problemset/problem/559/B) | Codeforces | ~1700 | Divide-and-conquer equivalence; needs care to avoid TLE |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Recursion idea |
|---|---------|----------|------------|----------------|
| 1 | [10. Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/) | LeetCode | Hard | Recurse on pattern/string indices, handle `*` branches, memoise |
| 2 | [87. Scramble String](https://leetcode.com/problems/scramble-string/) | LeetCode | Hard | Try every split, swapped and unswapped, with memoisation |
| 3 | [761. Special Binary String](https://leetcode.com/problems/special-binary-string/) | LeetCode | Hard | Decompose into special blocks, recurse inside, sort |
| 4 | [448C - Painting Fence](https://codeforces.com/problemset/problem/448/C) | Codeforces | ~1900 | solve(l, r, h): horizontal strokes vs vertical, recurse on gaps |
| 5 | [1156E - Special Segments of Permutation](https://codeforces.com/problemset/problem/1156/E) | Codeforces | ~2200 | Split at the max, iterate over the smaller side (small-to-large D&C) |