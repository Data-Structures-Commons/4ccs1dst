# Stacks & Queues Problem Set

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Stack/queue idea |
|---|---------|----------|------------|------------------|
| 1 | [844. Backspace String Compare](https://leetcode.com/problems/backspace-string-compare/) | LeetCode | Easy | Stack as a typing buffer: `#` pops the last character (skip it on an empty stack); follow-up: two pointers from the back in O(1) space |
| 2 | [20. Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | LeetCode | Easy | Push openers, match on closers, stack empty at the end |
| 3 | [C - Unification (ABC120 C)](https://atcoder.jp/contests/abc120/tasks/abc120_c) | AtCoder | ABC C | Cancel adjacent 0/1 pairs with a stack (or just count) |
| 4 | [C - Merge the balls (ABC351 C)](https://atcoder.jp/contests/abc351/tasks/abc351_c) | AtCoder | ABC C | Push each ball's exponent, then keep merging the top two while they are equal (store exponents, not 2^A) |
| 5 | [Maximum Element](https://www.hackerrank.com/challenges/maximum-element/problem) | HackerRank | Easy | Store the running max alongside each pushed value |
| 6 | [Equal Stacks](https://www.hackerrank.com/challenges/equal-stacks/problem) | HackerRank | Easy | Track each stack's height; keep popping from the tallest until all three heights match |
| 7 | [225. Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/) | LeetCode | Easy | Rotate the queue after each push so the newest element is at the front |
| 8 | [933. Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/) | LeetCode | Easy | Sliding time window: push to the back, pop expired entries from the front |
| 9 | [C - Snake Queue (ABC389 C)](https://atcoder.jp/contests/abc389/tasks/abc389_c) | AtCoder | ABC C | Array-backed queue with a head index and a running offset for removed snakes; never shift every position on dequeue |
| 10 | [1579E1 - Permutation Minimization by Deque](https://codeforces.com/problemset/problem/1579/E1) | Codeforces | ~1000 | Deque greedy: push to the front if smaller than the current front, otherwise to the back |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Stack/queue idea |
|---|---------|----------|------------|------------------|
| 1 | [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | LeetCode | Medium | Operand stack; pop two values, apply the operator, push the result |
| 2 | [946. Validate Stack Sequences](https://leetcode.com/problems/validate-stack-sequences/) | LeetCode | Medium | Simulate the stack: push each value, pop greedily while the top equals the next popped value |
| 3 | [D - Scope (ABC283 D)](https://atcoder.jp/contests/abc283/tasks/abc283_d) | AtCoder | ABC D | Stack of scopes: push a new frame on `(`, pop it on `)` and remove its letters from the box; a repeated letter is the failure case |
| 4 | [D - Take ABC (ABC328 D)](https://atcoder.jp/contests/abc328/tasks/abc328_d) | AtCoder | ABC D | Push characters; pop whenever the top three spell "ABC" (O(N) vs repeated string replace) |
| 5 | [155. Min Stack](https://leetcode.com/problems/min-stack/) | LeetCode | Medium | O(1) getMin with an auxiliary min stack |
| 6 | [Simple Text Editor](https://www.hackerrank.com/challenges/simple-text-editor/problem) | HackerRank | Medium | Undo stack: push the deleted text or the old length before each operation, pop to undo (store inverses, not full copies) |
| 7 | [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | LeetCode | Medium | First monotonic stack: next greater element |
| 8 | [622. Design Circular Queue](https://leetcode.com/problems/design-circular-queue/) | LeetCode | Medium | Fixed-size array ring buffer: head index + count, wrap with modulo; telling full from empty is the trap |
| 9 | [D - String Formation (ABC158 D)](https://atcoder.jp/contests/abc158/tasks/abc158_d) | AtCoder | ABC D | Deque plus a "reversed" flag: a reversal just swaps which end is the front (O(1) vs reversing the string) |
| 10 | [1234B2 - Social Network (hard version)](https://codeforces.com/problemset/problem/1234/B2) | Codeforces | ~1300 | Deque of the k most recent chats plus a set for O(1) "already on screen" checks; pop from the back when full |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Stack/queue idea |
|---|---------|----------|------------|------------------|
| 1 | [D - Cylinder (ABC247 D)](https://atcoder.jp/contests/abc247/tasks/abc247_d) | AtCoder | ABC D | Queue of (value, count) pairs, i.e. run-length encoding, so huge pushes are O(1) |
| 2 | [1179A - Valeriy and Deque](https://codeforces.com/problemset/problem/1179/A) | Codeforces | ~1500 | Simulate the deque until the maximum reaches the front, then the rest cycles with period n-1 (queries up to 1e18) |
| 3 | [402. Remove K Digits](https://leetcode.com/problems/remove-k-digits/) | LeetCode | Medium | Greedy increasing stack: pop larger digits while k > 0; spend leftover k from the end and strip leading zeros |
| 4 | [907. Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/) | LeetCode | Medium | Monotonic stack for previous/next smaller, then count each element's contribution; watch ties |
| 5 | [227. Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii/) | LeetCode | Medium | Stack of signed terms: apply * and / to the top immediately, push +/- terms, sum at the end (division truncates toward zero) |
| 6 | [394. Decode String](https://leetcode.com/problems/decode-string/) | LeetCode | Medium | Two stacks (counts and partial strings) for nested `k[...]` |
| 7 | [D - Mismatched Parentheses (ABC307 D)](https://atcoder.jp/contests/abc307/tasks/abc307_d) | AtCoder | ABC D | Stack of open-bracket positions; remove matched `( … )` blocks greedily in one pass |
| 8 | [5C - Longest Regular Bracket Sequence](https://codeforces.com/problemset/problem/5/C) | Codeforces | ~1900 | Stack of indices + DP to join adjacent valid blocks; also count the longest ones |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Stack/queue idea |
|---|---------|----------|------------|------------------|
| 1 | [224. Basic Calculator](https://leetcode.com/problems/basic-calculator/) | LeetCode | Hard | Stack of (result, sign) for nested parentheses and unary minus |
| 2 | [85. Maximal Rectangle](https://leetcode.com/problems/maximal-rectangle/) | LeetCode | Hard | Treat each row as a histogram and run a monotonic stack per row |
| 3 | [Poisonous Plants](https://www.hackerrank.com/challenges/poisonous-plants/problem) | HackerRank | Hard | Stack of (pesticide, days-to-die); a plant dies one day after the slowest one it absorbs |
| 4 | [1407D - Discrete Centrifugal Jumps](https://codeforces.com/problemset/problem/1407/D) | Codeforces | ~2200 | Two monotonic stacks (increasing and decreasing) to find valid DP transitions in O(n) |
| 5 | [862. Shortest Subarray with Sum at Least K](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/) | LeetCode | Hard | Monotonic deque on prefix sums (negatives break the usual sliding window) |
