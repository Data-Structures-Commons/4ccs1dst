# Stacks & Queues Problem Set

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Stack/queue idea |
|---|---------|----------|------------|------------------|
| 1 | [20. Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | LeetCode | Easy | Push openers, match on closers, stack empty at the end |
| 2 | [225. Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/) | LeetCode | Easy | Rotate the queue after each push so the newest element is at the front |
| 3 | [933. Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/) | LeetCode | Easy | Sliding time window: push to the back, pop expired entries from the front |
| 4 | [Maximum Element](https://www.hackerrank.com/challenges/maximum-element/problem) | HackerRank | Easy | Store the running max alongside each pushed value |
| 5 | [C - Unification (ABC120 C)](https://atcoder.jp/contests/abc120/tasks/abc120_c) | AtCoder | ABC C | Cancel adjacent 0/1 pairs with a stack (or just count) |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Stack/queue idea |
|---|---------|----------|------------|------------------|
| 1 | [155. Min Stack](https://leetcode.com/problems/min-stack/) | LeetCode | Medium | O(1) getMin with an auxiliary min stack |
| 2 | [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | LeetCode | Medium | Operand stack; pop two values, apply the operator, push the result |
| 3 | [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | LeetCode | Medium | First monotonic stack: next greater element |
| 4 | [Balanced Brackets](https://www.hackerrank.com/challenges/balanced-brackets/problem) | HackerRank | Medium | Several bracket types; check the stack top matches each closer |
| 5 | [D - Take ABC (ABC328 D)](https://atcoder.jp/contests/abc328/tasks/abc328_d) | AtCoder | ABC D | Push characters; pop whenever the top three spell "ABC" (O(N) vs repeated string replace) |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Stack/queue idea |
|---|---------|----------|------------|------------------|
| 1 | [394. Decode String](https://leetcode.com/problems/decode-string/) | LeetCode | Medium | Two stacks (counts and partial strings) for nested `k[...]` |
| 2 | [907. Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/) | LeetCode | Medium | Monotonic stack for previous/next smaller, then count each element's contribution; watch ties |
| 3 | [D - Cylinder (ABC247 D)](https://atcoder.jp/contests/abc247/tasks/abc247_d) | AtCoder | ABC D | Queue of (value, count) pairs, i.e. run-length encoding, so huge pushes are O(1) |
| 4 | [D - Mismatched Parentheses (ABC307 D)](https://atcoder.jp/contests/abc307/tasks/abc307_d) | AtCoder | ABC D | Stack of open-bracket positions; remove matched `( … )` blocks greedily in one pass |
| 5 | [5C - Longest Regular Bracket Sequence](https://codeforces.com/problemset/problem/5/C) | Codeforces | ~1900 | Stack of indices + DP to join adjacent valid blocks; also count the longest ones |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Stack/queue idea |
|---|---------|----------|------------|------------------|
| 1 | [224. Basic Calculator](https://leetcode.com/problems/basic-calculator/) | LeetCode | Hard | Stack of (result, sign) for nested parentheses and unary minus |
| 2 | [85. Maximal Rectangle](https://leetcode.com/problems/maximal-rectangle/) | LeetCode | Hard | Treat each row as a histogram and run a monotonic stack per row |
| 3 | [862. Shortest Subarray with Sum at Least K](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/) | LeetCode | Hard | Monotonic deque on prefix sums (negatives break the usual sliding window) |
| 4 | [Poisonous Plants](https://www.hackerrank.com/challenges/poisonous-plants/problem) | HackerRank | Hard | Stack of (pesticide, days-to-die); a plant dies one day after the slowest one it absorbs |
| 5 | [1407D - Discrete Centrifugal Jumps](https://codeforces.com/problemset/problem/1407/D) | Codeforces | ~2200 | Two monotonic stacks (increasing and decreasing) to find valid DP transitions in O(n) |