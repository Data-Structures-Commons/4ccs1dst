# Maps & Dictionaries Problem Set

Builds up from frequency counting with hash maps, to grouping by canonical keys, to ordered maps (lower_bound, min/max of keys), and finally to hashing whole sets or states as map keys.

---

## Tier 1: Easy

| # | Problem | Platform | Difficulty | Map idea |
|---|---------|----------|------------|----------|
| 1 | [706. Design HashMap](https://leetcode.com/problems/design-hashmap/) | LeetCode | Easy | Build the map yourself: bucket array, index = key mod size, chain collisions in a list |
| 2 | [242. Valid Anagram](https://leetcode.com/problems/valid-anagram/) | LeetCode | Easy | Character frequency map; compare or increment/decrement |
| 3 | [383. Ransom Note](https://leetcode.com/problems/ransom-note/) | LeetCode | Easy | Count the available letters, then consume them |
| 4 | [Game of Thrones - I](https://www.hackerrank.com/challenges/game-of-thrones/problem) | HackerRank | Easy | Count characters; a palindrome anagram exists iff at most one count is odd |
| 5 | [Two Strings](https://www.hackerrank.com/challenges/two-strings/problem) | HackerRank | Easy | Set intersection: any shared character means a shared substring |
| 6 | [205. Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/) | LeetCode | Easy | Two maps (or map + seen set) to enforce a one-to-one mapping |
| 7 | [4C - Registration system](https://codeforces.com/problemset/problem/4/C) | Codeforces | ~1300 | Map name → count to generate name1, name2, … |
| 8 | [C - The Kth Time Query (ABC235 C)](https://atcoder.jp/contests/abc235/tasks/abc235_c) | AtCoder | ABC C | Map value → list of its positions; answer pos[x][k−1], or −1 if the list is too short |
| 9 | [C - FF (ABC278 C)](https://atcoder.jp/contests/abc278/tasks/abc278_c) | AtCoder | ABC C | Set of (follower, followee) tuples with insert/erase; mutual = both (a, b) and (b, a) present |
| 10 | [1703D - Double Strings](https://codeforces.com/problemset/problem/1703/D) | Codeforces | ~1100 | Put every string in a set; try each split of s and look up both halves (avoids O(n²) pairs) |

## Tier 2: Medium

| # | Problem | Platform | Difficulty | Map idea |
|---|---------|----------|------------|----------|
| 1 | [438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/) | LeetCode | Medium | Fixed-size window count map: add the entering char, remove the leaving one, compare with p's map |
| 2 | [49. Group Anagrams](https://leetcode.com/problems/group-anagrams/) | LeetCode | Medium | Canonical key (sorted string or count tuple) → list of words |
| 3 | [Sherlock and Anagrams](https://www.hackerrank.com/challenges/sherlock-and-anagrams/problem) | HackerRank | Medium | Map from each substring's signature to a count; add C(count, 2) |
| 4 | [D - Replacing (ABC171 D)](https://atcoder.jp/contests/abc171/tasks/abc171_d) | AtCoder | ABC D | Value → count map as a compressed array; "replace all B with C" updates the running sum in O(1) |
| 5 | [Frequency Queries](https://www.hackerrank.com/challenges/frequency-queries/problem) | HackerRank | Medium | Two maps kept in sync (value → count, count → how many values); trap: deleting an absent value |
| 6 | [C - Max - Min Query (ABC253 C)](https://atcoder.jp/contests/abc253/tasks/abc253_c) | AtCoder | ABC C | Ordered multiset / map of counts: first and last keys give min and max |
| 7 | [128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | LeetCode | Medium | Hash set; only start counting from values with no predecessor, O(n) |
| 8 | [702B - Powers of Two](https://codeforces.com/problemset/problem/702/B) | Codeforces | ~1500 | For each a_i, look up 2^k − a_i in the map of earlier values |
| 9 | [454. 4Sum II](https://leetcode.com/problems/4sum-ii/) | LeetCode | Medium | Meet in the middle: count every a+b in a map, then add count[−(c+d)] for each c+d |
| 10 | [1974C - Beautiful Triple Pairs](https://codeforces.com/problemset/problem/1974/C) | Codeforces | ~1400 | Keys = triple with one slot wildcarded; count matches, then subtract exact-triple matches |

## Tier 3: Medium-Hard

| # | Problem | Platform | Difficulty | Map idea |
|---|---------|----------|------------|----------|
| 1 | [380. Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) | LeetCode | Medium | Map value → index into an array; delete by swapping with the last element |
| 2 | [1296C - Yet Another Walking Robot](https://codeforces.com/problemset/problem/1296/C) | Codeforces | ~1500 | Map (x, y) position → last step index; the shortest gap between repeats is the loop to remove |
| 3 | [Count Triplets](https://www.hackerrank.com/challenges/count-triplets-1/problem) | HackerRank | Medium | Two maps (left counts, pending pairs) for geometric triplets in one pass |
| 4 | [981. Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) | LeetCode | Medium | Map key → sorted (timestamp, value) list; binary search / floor lookup |
| 5 | [D - Cutting Woods (ABC217 D)](https://atcoder.jp/contests/abc217/tasks/abc217_d) | AtCoder | ABC D | Ordered set of cut points; lower_bound gives the surrounding cuts |
| 6 | [D - Linear Probing (ABC228 D)](https://atcoder.jp/contests/abc228/tasks/abc228_d) | AtCoder | ABC D | Simulate an open-addressing hash table; find the next free slot with a "next free" pointer array plus path compression (wrap around) |
| 7 | [895. Maximum Frequency Stack](https://leetcode.com/problems/maximum-frequency-stack/) | LeetCode | Hard | Map value → freq plus map freq → stack of values; pop from the stack at maxFreq |
| 8 | [1029D - Concatenated Multiples](https://codeforces.com/problemset/problem/1029/D) | Codeforces | ~1900 | For each digit length L, a map of (a·10^L mod k); look up the complement of each b |

## Tier 4: Hard

| # | Problem | Platform | Difficulty | Map idea |
|---|---------|----------|------------|----------|
| 1 | [149. Max Points on a Line](https://leetcode.com/problems/max-points-on-a-line/) | LeetCode | Hard | Per anchor point, map normalised slope (dy/g, dx/g with a fixed sign) → count |
| 2 | [76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | LeetCode | Hard | Need/have frequency maps + a counter of satisfied characters while sliding the window |
| 3 | [30. Substring with Concatenation of All Words](https://leetcode.com/problems/substring-with-concatenation-of-all-words/) | LeetCode | Hard | Word-count map, sliding windows at each offset mod word length |
| 4 | [E - Prefix Equality (ABC250 E)](https://atcoder.jp/contests/abc250/tasks/abc250_e) | AtCoder | ABC E | Hash each prefix's *set* (sum of random values per distinct element) and compare |
| 5 | [1418G - Three Occurrences](https://codeforces.com/problemset/problem/1418/G) | Codeforces | 2500 | Map from a prefix "signature" (counts mod 3, hashed) → count, with a moving left bound |
