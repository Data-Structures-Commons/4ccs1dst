# Maps & Dictionaries Problem Set (20 problems, 4 tiers)

Builds up from frequency counting with hash maps, to grouping by canonical keys, to ordered maps (lower_bound, min/max of keys), and finally to hashing whole sets or states as map keys.

---

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Map idea |
|---|---------|----------|------------|----------|
| 1 | [242. Valid Anagram](https://leetcode.com/problems/valid-anagram/) | LeetCode | Easy | Character frequency map; compare or increment/decrement |
| 2 | [383. Ransom Note](https://leetcode.com/problems/ransom-note/) | LeetCode | Easy | Count the available letters, then consume them |
| 3 | [205. Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/) | LeetCode | Easy | Two maps (or map + seen set) to enforce a one-to-one mapping |
| 4 | [Two Strings](https://www.hackerrank.com/challenges/two-strings/problem) | HackerRank | Easy | Set intersection: any shared character means a shared substring |
| 5 | [4C - Registration system](https://codeforces.com/problemset/problem/4/C) | Codeforces | ~1300 | Map name → count to generate name1, name2, … |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Map idea |
|---|---------|----------|------------|----------|
| 1 | [49. Group Anagrams](https://leetcode.com/problems/group-anagrams/) | LeetCode | Medium | Canonical key (sorted string or count tuple) → list of words |
| 2 | [128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | LeetCode | Medium | Hash set; only start counting from values with no predecessor, O(n) |
| 3 | [Sherlock and Anagrams](https://www.hackerrank.com/challenges/sherlock-and-anagrams/problem) | HackerRank | Medium | Map from each substring's signature to a count; add C(count, 2) |
| 4 | [C - Max - Min Query (ABC253 C)](https://atcoder.jp/contests/abc253/tasks/abc253_c) | AtCoder | ABC C | Ordered multiset / map of counts: first and last keys give min and max |
| 5 | [702B - Powers of Two](https://codeforces.com/problemset/problem/702/B) | Codeforces | ~1500 | For each a_i, look up 2^k − a_i in the map of earlier values |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Map idea |
|---|---------|----------|------------|----------|
| 1 | [380. Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) | LeetCode | Medium | Map value → index into an array; delete by swapping with the last element |
| 2 | [981. Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) | LeetCode | Medium | Map key → sorted (timestamp, value) list; binary search / floor lookup |
| 3 | [Count Triplets](https://www.hackerrank.com/challenges/count-triplets-1/problem) | HackerRank | Medium | Two maps (left counts, pending pairs) for geometric triplets in one pass |
| 4 | [D - Cutting Woods (ABC217 D)](https://atcoder.jp/contests/abc217/tasks/abc217_d) | AtCoder | ABC D | Ordered set of cut points; lower_bound gives the surrounding cuts |
| 5 | [1029D - Concatenated Multiples](https://codeforces.com/problemset/problem/1029/D) | Codeforces | ~1900 | For each digit length L, a map of (a·10^L mod k); look up the complement of each b |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Map idea |
|---|---------|----------|------------|----------|
| 1 | [76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | LeetCode | Hard | Need/have frequency maps + a counter of satisfied characters while sliding the window |
| 2 | [149. Max Points on a Line](https://leetcode.com/problems/max-points-on-a-line/) | LeetCode | Hard | Per anchor point, map normalised slope (dy/g, dx/g with a fixed sign) → count |
| 3 | [30. Substring with Concatenation of All Words](https://leetcode.com/problems/substring-with-concatenation-of-all-words/) | LeetCode | Hard | Word-count map, sliding windows at each offset mod word length |
| 4 | [E - Prefix Equality (ABC250 E)](https://atcoder.jp/contests/abc250/tasks/abc250_e) | AtCoder | ABC E | Hash each prefix's *set* (sum of random values per distinct element) and compare |
| 5 | [1418G - Three Occurrences](https://codeforces.com/problemset/problem/1418/G) | Codeforces | 2500 | Map from a prefix "signature" (counts mod 3, hashed) → count, with a moving left bound |