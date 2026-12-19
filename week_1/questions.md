# Recursion Problem Set

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Recursion idea |
|---|---------|----------|------------|----------------|
| 1 | [A - A Recursive Function (ABC273 A)](https://atcoder.jp/contests/abc273/tasks/abc273_a) | AtCoder | ABC A | Implement a recursive definition directly (factorial) |
| 2 | [344. Reverse String](https://leetcode.com/problems/reverse-string/) | LeetCode | Easy | Swap the two ends, recurse on the inner range (base case: l >= r) |
| 3 | [509. Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) | LeetCode | Easy | Base cases + two-branch recurrence (then memoise) |
| 4 | [C - 1 2 1 3 1 2 1 (ABC247 C)](https://atcoder.jp/contests/abc247/tasks/abc247_c) | AtCoder | ABC C | S(n) = S(n-1) + n + S(n-1) |
| 5 | [C - Sierpinski carpet (ABC357 C)](https://atcoder.jp/contests/abc357/tasks/abc357_c) | AtCoder | ABC C | Level-K grid = 3x3 copies of level K-1 with the centre block blank |
| 6 | [1863. Sum of All Subset XOR Totals](https://leetcode.com/problems/sum-of-all-subset-xor-totals/) | LeetCode | Easy | Include/exclude each element, carrying the running XOR down the recursion |
| 7 | [C - Enumerate Sequences (ABC367 C)](https://atcoder.jp/contests/abc367/tasks/abc367_c) | AtCoder | ABC C | Recursion of depth N picks each A_i in 1..R_i; print sums divisible by K in lexicographic order |
| 8 | [1950D - Product of Binary Decimals](https://codeforces.com/problemset/problem/1950/D) | Codeforces | ~1100 | Divide by any binary decimal (10, 11, 101, ...) and recurse on the quotient; base case n = 1 |
| 9 | [Game of Stones](https://www.hackerrank.com/challenges/game-of-stones-1/problem) | HackerRank | Easy | win(n) = some move of 2/3/5 leads to a losing state; memoise (spot the n % 7 pattern only afterwards) |
| 10 | [535B - Tavas and SaDDas](https://codeforces.com/problemset/problem/535/B) | Codeforces | ~1100 | index(s) = 2*index(prefix) + (1 if last digit is 4 else 2); recurse on the prefix |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Recursion idea |
|---|---------|----------|------------|----------------|
| 1 | [Recursive Digit Sum](https://www.hackerrank.com/challenges/recursive-digit-sum/problem) | HackerRank | Medium | Reduce digit sum recursively (watch the huge input) |
| 2 | [50. Pow(x, n)](https://leetcode.com/problems/powx-n/) | LeetCode | Medium | Fast exponentiation, halving the exponent |
| 3 | [779. K-th Symbol in Grammar](https://leetcode.com/problems/k-th-symbol-in-grammar/) | LeetCode | Medium | Relate position k in row n to its parent in row n-1 |
| 4 | [D - Yet Another Recursive Function (ABC275 D)](https://atcoder.jp/contests/abc275/tasks/abc275_d) | AtCoder | ABC D | f(n) = f(n/2) + f(n/3) with memoisation, n up to 10^18 |
| 5 | [22. Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | LeetCode | Medium | Backtrack on open/close counts; only add ')' while close < open |
| 6 | [D - Keep Distance (ABC382 D)](https://atcoder.jp/contests/abc382/tasks/abc382_d) | AtCoder | ABC D | Enumerate sequences with gaps >= 10, pruning when the remaining slots cannot fit under M |
| 7 | [Password Cracker](https://www.hackerrank.com/challenges/password-cracker/problem) | HackerRank | Medium | Try each password as a prefix, recurse on the rest; memoise failed positions or it blows up |
| 8 | [486. Predict the Winner](https://leetcode.com/problems/predict-the-winner/) | LeetCode | Medium | Minimax on [i, j]: best difference = max(a[i] - f(i+1, j), a[j] - f(i, j-1)); memoise |
| 9 | [1490D - Permutation Transformation](https://codeforces.com/problemset/problem/1490/D) | Codeforces | ~1200 | Build a tree by splitting at the maximum, recurse left/right |
| 10 | [1741D - Masha and a Beautiful Tree](https://codeforces.com/problemset/problem/1741/D) | Codeforces | ~1300 | Fix each half recursively, swap if left block > right block, count swaps or return -1 |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Recursion idea |
|---|---------|----------|------------|----------------|
| 1 | [The Power Sum](https://www.hackerrank.com/challenges/the-power-sum/problem) | HackerRank | Medium | Include/exclude each base, recursive counting |
| 2 | [D - Christmas (ABC115 D)](https://atcoder.jp/contests/abc115/tasks/abc115_d) | AtCoder | ABC D (400 pts) | Level-L burger: count patties in the first X layers recursively |
| 3 | [51. N-Queens](https://leetcode.com/problems/n-queens/) | LeetCode | Hard | Place row by row, tracking used columns and both diagonals (r+c, r-c); undo on return |
| 4 | [D - Dance (ABC236 D)](https://atcoder.jp/contests/abc236/tasks/abc236_d) | AtCoder | ABC D | Always pair the smallest unpaired person with each candidate partner, XOR down the recursion; (2N-1)!! leaves, not (2N)! |
| 5 | [241. Different Ways to Add Parentheses](https://leetcode.com/problems/different-ways-to-add-parentheses/) | LeetCode | Medium | Split at every operator, combine sub-results |
| 6 | [932. Beautiful Array](https://leetcode.com/problems/beautiful-array/) | LeetCode | Medium | f(n) = [2x-1 for x in f(ceil(n/2))] + [2x for x in f(floor(n/2))]; odds and evens can never average |
| 7 | [1385D - a-Good String](https://codeforces.com/problemset/problem/1385/D) | Codeforces | ~1500 | Try both halves at each level, take the cheaper |
| 8 | [559B - Equivalent Strings](https://codeforces.com/problemset/problem/559/B) | Codeforces | ~1700 | Divide-and-conquer equivalence; needs care to avoid TLE |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Recursion idea |
|---|---------|----------|------------|----------------|
| 1 | [10. Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/) | LeetCode | Hard | Recurse on pattern/string indices, handle `*` branches, memoise |
| 2 | [87. Scramble String](https://leetcode.com/problems/scramble-string/) | LeetCode | Hard | Try every split, swapped and unswapped, with memoisation |
| 3 | [761. Special Binary String](https://leetcode.com/problems/special-binary-string/) | LeetCode | Hard | Decompose into special blocks, recurse inside, sort |
| 4 | [448C - Painting Fence](https://codeforces.com/problemset/problem/448/C) | Codeforces | ~1900 | solve(l, r, h): horizontal strokes vs vertical, recurse on gaps |
| 5 | [1156E - Special Segments of Permutation](https://codeforces.com/problemset/problem/1156/E) | Codeforces | ~2200 | Split at the max, iterate over the smaller side (small-to-large D&C) |
