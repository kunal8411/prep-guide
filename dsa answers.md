# DSA: Interview Answers (Basic to Advanced)

Every pattern is explained in plain words first, then shown with a small walkthrough, a reusable template, and classic problems solved step by step: the statement, the brute force and why it's slow, the optimal idea, clean code, a dry run, complexity, and edge cases. Each group ends with **tricky follow-up questions and answers**. All code is JavaScript (it reads as TypeScript too) and runs in Node 20+.

At 6+ years, interviewers expect more than a working answer. They want the brute force first, then the optimization with a reason, clean code with good names, a dry run on an example, and the time and space complexity said out loud. This file is written to train exactly that.

---

## Contents

**Foundations**
0. Big-O basics, complexity cheat sheet, how to recognize the pattern, JavaScript toolkit for DSA

**Patterns (in order of how often they come up)**
1. Arrays and hashing, two pointers, sliding window, prefix sums
2. Stack: valid parentheses, monotonic stack, next greater element
3. Binary search, including binary search on the answer
4. Linked lists: reverse, cycle detection (Floyd), merge, reorder
5. Trees: traversals, BFS by level, validate a BST, LCA, diameter, serialize
6. Heaps: top K, merge K sorted lists, median of a stream
7. Graphs: BFS and DFS, islands, topological sort, Dijkstra, union-find
8. Intervals: merge, insert, meeting rooms
9. Backtracking: subsets, permutations, combination sum, N-Queens
10. Dynamic programming: 1D and 2D
11. Greedy, tries, bit manipulation
12. Data-structure design: LRU, LFU, min stack, time-based key-value store

**Wrap-up**
13. Pattern cheat sheet
14. How to talk through a problem in the interview

---

# FOUNDATIONS

## 0. Big-O basics

### What Big-O means
Big-O describes **how the running time (or memory) grows as the input grows**. It ignores the exact speed of the machine and looks only at the shape of the growth.

**In plain words:** you're asked to find a name in a phone book.
- Read every page from the start: double the book, double the time. That's **O(n)**.
- Open the middle, decide if the name is before or after, throw away half, repeat: double the book and it takes just **one more step**. That's **O(log n)**.
- Compare every name with every other name to find duplicates: double the book, **four times** the work. That's **O(n²)**.

### The rules for working it out
1. **Drop constants.** `O(2n)` is `O(n)`. `O(n/2)` is `O(n)`.
2. **Drop smaller terms.** `O(n² + n)` is `O(n²)`.
3. **Steps one after another add up:** a loop over `n`, then a loop over `m`, is `O(n + m)`.
4. **Nested steps multiply:** a loop over `n` inside a loop over `m` is `O(n · m)`.
5. **Different inputs get different letters.** Comparing two arrays is `O(a · b)`, not `O(n²)`.
6. **Halving each step is `log n`.** Binary search, a balanced tree's height, "while n > 1: n = n / 2".
7. **Recursion is roughly `branches ^ depth`.** Naive Fibonacci has 2 branches and depth n, so it's `O(2ⁿ)`.
8. **Space includes the recursion stack.** A DFS on a tree of height h uses `O(h)` extra space, even with no arrays.

```js
// O(n): one pass
for (let i = 0; i < n; i++) {}

// O(n²): nested
for (let i = 0; i < n; i++) for (let j = 0; j < n; j++) {}

// O(n²) too: the inner loop runs n-1, n-2, ... 1 times = n(n-1)/2
for (let i = 0; i < n; i++) for (let j = i + 1; j < n; j++) {}

// O(log n): halving
for (let i = n; i > 1; i = Math.floor(i / 2)) {}

// O(n log n): n times a log n step (sorting, or n heap pushes)
for (let i = 0; i < n; i++) for (let j = 1; j < n; j *= 2) {}
```

### Amortized complexity
Some operations are usually cheap but occasionally expensive. **Amortized** cost is the average over a long run of operations.

**Example:** `array.push`. A JavaScript array has spare room. When it fills up, the engine allocates a bigger block (about double) and copies everything, which is `O(n)`. But that happens so rarely (after 1, 2, 4, 8, 16... pushes) that the total cost of n pushes is about `2n`, so each push is **O(1) amortized**.

### Best, average and worst case
- Quicksort: average `O(n log n)`, worst `O(n²)` (already sorted with a bad pivot).
- Hash map lookup: average `O(1)`, worst `O(n)` (every key in one bucket).
- In interviews, say the **worst case** unless you explicitly say "average" or "amortized".

### Complexity cheat sheet

**How big can n be for each complexity?** (About 10⁸ simple operations per second is a safe guess.)

| n up to | Complexity that fits | Typical technique |
|---|---|---|
| 10–12 | O(n!) | Permutations, brute force all orders |
| 20–25 | O(2ⁿ) | Subsets, backtracking, bitmask DP |
| 100–500 | O(n³) | Triple loop, Floyd–Warshall, interval DP |
| 1,000–5,000 | O(n²) | Nested loops, 2D DP |
| 10⁵–10⁶ | O(n log n) | Sorting, heaps, binary search per element |
| 10⁷–10⁸ | O(n) | One pass, hashing, two pointers |
| Bigger | O(log n) or O(1) | Binary search, math |

**This table is a hint generator:** if the problem says `n ≤ 10⁵`, the interviewer wants `O(n log n)` or better. If it says `n ≤ 20`, backtracking is fine.

**Common data structures in JavaScript:**

| Structure | Access | Search | Insert | Delete | Notes |
|---|---|---|---|---|---|
| Array | O(1) by index | O(n) | O(1) amortized at the end, O(n) at the start or middle | O(1) at the end, O(n) elsewhere | `shift`/`unshift`/`splice` are O(n) |
| Map / Set | — | O(1) average | O(1) average | O(1) average | Keep insertion order; any key type |
| Object as a map | — | O(1) average | O(1) average | O(1) average | String/Symbol keys only; prototype keys can collide |
| String | O(1) by index | O(n) | O(n) (strings are immutable) | O(n) | Build with an array and `join` |
| Linked list | O(n) | O(n) | O(1) with a node reference | O(1) with a node reference | Build your own |
| Binary heap | O(1) for the top | O(n) | O(log n) | O(log n) for the top | Build your own (section 6) |
| Balanced BST | O(log n) | O(log n) | O(log n) | O(log n) | Not built in; use a sorted array plus binary search, or a heap |
| Stack (array) | O(1) top | — | O(1) `push` | O(1) `pop` | |
| Queue (array) | O(1) front | — | O(1) `push` | **O(n) `shift`** | Use a head index for O(1) |

**Sorting algorithms:**

| Algorithm | Best | Average | Worst | Space | Stable? |
|---|---|---|---|---|---|
| Merge sort | n log n | n log n | n log n | O(n) | Yes |
| Quicksort | n log n | n log n | n² | O(log n) | No |
| Heap sort | n log n | n log n | n log n | O(1) | No |
| Insertion sort | n | n² | n² | O(1) | Yes |
| Counting / bucket | n + k | n + k | n² (bucket) | O(n + k) | Yes |
| `Array.prototype.sort` (V8: TimSort) | n | n log n | n log n | O(n) | Yes (guaranteed since ES2019) |

### How to recognize the pattern from the problem statement

| If the problem says... | Think of... |
|---|---|
| "Sorted array", "find a target", "minimum X such that..." | Binary search (or binary search on the answer) |
| "Pair or triplet that sums to X" in a sorted array | Two pointers |
| "Pair that sums to X", unsorted, or "have I seen this before" | Hash map / set |
| "Contiguous subarray or substring", "longest/shortest window with..." | Sliding window |
| "Subarray sum equals K" with negatives, "range sums" | Prefix sums plus a hash map |
| "Next greater/smaller element", "how many days until warmer", "histogram" | Monotonic stack |
| "Matching brackets", "undo", "nested structure", "evaluate expression" | Stack |
| "Linked list cycle", "middle of list", "Nth from the end" | Fast and slow pointers |
| "Top K", "K-th largest", "K closest", "merge K sorted" | Heap |
| "Median of a stream" | Two heaps |
| "Tree", "path", "depth", "ancestor" | DFS (recursion) |
| "Level by level", "minimum steps", "shortest path, unweighted" | BFS |
| "Grid of 0s and 1s", "islands", "regions" | DFS/BFS on a grid |
| "Dependencies", "prerequisites", "build order" | Topological sort |
| "Shortest path with weights" (non-negative) | Dijkstra |
| "Connected components", "are these connected", "redundant edge" | Union-find |
| "Overlapping intervals", "meetings", "schedules" | Sort by start (or end) plus sweep |
| "All combinations / subsets / permutations", "generate all" | Backtracking |
| "Number of ways", "min/max cost", "can you reach", choices that overlap | Dynamic programming |
| "Prefix", "autocomplete", "dictionary of words" | Trie |
| "Appears once while others appear twice", "without extra space", powers of 2 | Bit manipulation (XOR) |
| "Locally best choice gives globally best", "intervals by end time", "jumps" | Greedy |
| "Design a data structure with O(1) get and put" | Hash map plus a linked list (or similar combo) |

### JavaScript toolkit for DSA
Things that trip people up when coding DSA in JavaScript:

```js
// 1. Sorting numbers: the default sort compares as STRINGS
[10, 9, 1].sort();               // [1, 10, 9]  wrong
[10, 9, 1].sort((a, b) => a - b); // [1, 9, 10]  right

// 2. 2D arrays: never use fill with an object or array (every row is the SAME array)
const bad = new Array(3).fill([]);          // bad[0] === bad[1]
const grid = Array.from({ length: 3 }, () => new Array(4).fill(0)); // correct

// 3. Queue in O(1): don't use shift() in a BFS on big inputs
const queue = [start];
let head = 0;
while (head < queue.length) {
  const node = queue[head++];   // O(1) "dequeue"
  // ... queue.push(next)
}

// 4. Integer division and the middle index
const mid = lo + ((hi - lo) >> 1);   // or Math.floor((lo + hi) / 2)
Math.trunc(-7 / 2);                  // -3 (truncate toward zero, like C/Java)
Math.floor(-7 / 2);                  // -4

// 5. Character to index
'c'.charCodeAt(0) - 97;              // 2
String.fromCharCode(97 + 2);         // 'c'

// 6. Map with a default value
map.set(key, (map.get(key) ?? 0) + 1);

// 7. Infinity for min/max initialization
let best = Infinity;

// 8. Arrays and objects as Map keys are compared BY REFERENCE
const m = new Map();
m.set([1, 2], 'x');
m.get([1, 2]);                       // undefined. Use a string key: `${r},${c}`

// 9. Strings are immutable: build with an array, then join
const parts = [];
parts.push('a');
parts.join('');

// 10. Bitwise operators work on 32-bit signed integers
1 << 31;                             // -2147483648
(1 << 31) >>> 0;                     // 2147483648 (unsigned)

// 11. Big numbers: Number is exact only up to 2^53 - 1
Number.MAX_SAFE_INTEGER;             // 9007199254740991; use BigInt beyond (10n ** 20n)

// 12. Copy an array: [...arr] or arr.slice() (both O(n))
```

---

# PATTERNS

## 1. Arrays and hashing, two pointers, sliding window, prefix sums

### 1A. Arrays and hashing

**In plain words:** a hash map is a coat check. You hand over your coat (value) and get a ticket (key). Later, you show the ticket and get the coat back immediately, without searching through every coat. That turns "have I seen this before?" from O(n) (scan the whole array) into O(1).

**When to use it:**
- "Have I seen X before?" → `Set`
- "How many times does X appear?" → `Map` of counts
- "Where did I see X?" → `Map` of value → index
- "Group things that share a property" → `Map` of key → list

**Template:**
```js
function countFrequencies(items) {
  const counts = new Map();
  for (const item of items) {
    counts.set(item, (counts.get(item) ?? 0) + 1);
  }
  return counts;
}
```

---

#### Problem 1.1: Two Sum
**Statement:** given an array `nums` and a `target`, return the indices of the two numbers that add up to `target`. Exactly one solution exists; you may not use the same element twice.

**Brute force:** check every pair with two nested loops. `O(n²)` time. For `n = 10⁵` that's 10¹⁰ checks, far too slow.

**Optimal idea:** while walking the array, for each number `x` ask "have I already seen `target - x`?" A map from value to index answers that in O(1).

```js
function twoSum(nums, target) {
  const seen = new Map(); // value -> index
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (seen.has(need)) return [seen.get(need), i];
    seen.set(nums[i], i); // store AFTER checking, so we never pair an element with itself
  }
  return []; // the problem guarantees a solution, but be safe
}
```

**Dry run:** `nums = [2, 7, 11, 15]`, `target = 9`
```
i=0  x=2   need=7   seen={}          not found -> seen={2:0}
i=1  x=7   need=2   seen={2:0}       found at 0 -> return [0, 1]
```

**Complexity:** O(n) time, O(n) space.

**Edge cases:** duplicates (`[3, 3]`, target 6: works because we check before inserting), negative numbers (fine), no solution (return `[]`).

---

#### Problem 1.2: Valid Anagram and Contains Duplicate (warm-ups)
**Valid Anagram:** are `s` and `t` made of the same letters in the same counts?
```js
function isAnagram(s, t) {
  if (s.length !== t.length) return false;
  const counts = new Array(26).fill(0);
  for (let i = 0; i < s.length; i++) {
    counts[s.charCodeAt(i) - 97]++;
    counts[t.charCodeAt(i) - 97]--;
  }
  return counts.every((c) => c === 0);
}
```
O(n) time, O(1) space (26 letters is constant). Sorting both strings works too but is O(n log n). For Unicode, use a `Map` instead of the 26-slot array.

**Contains Duplicate:**
```js
const containsDuplicate = (nums) => new Set(nums).size !== nums.length;
```
O(n) time, O(n) space. Without extra space: sort and compare neighbours, O(n log n).

---

#### Problem 1.3: Group Anagrams
**Statement:** group words that are anagrams of each other. `["eat","tea","tan","ate","nat","bat"]` → `[["eat","tea","ate"],["tan","nat"],["bat"]]`.

**Brute force:** compare each word with every group using `isAnagram`. O(n² · k) where k is the word length.

**Optimal idea:** anagrams share a **signature**. Use it as a map key.
- Signature A: the sorted letters (`"eat"` → `"aet"`). Costs O(k log k) per word.
- Signature B: the letter counts (`"eat"` → `"1#0#0#0#1#...#1#..."`). Costs O(k) per word.

```js
function groupAnagrams(words) {
  const groups = new Map(); // signature -> list of words
  for (const word of words) {
    const counts = new Array(26).fill(0);
    for (const ch of word) counts[ch.charCodeAt(0) - 97]++;
    const key = counts.join('#'); // '#' avoids ambiguity: [1,11] vs [11,1]
    if (!groups.has(key)) groups.set(key, []);
    groups.get(key).push(word);
  }
  return [...groups.values()];
}
```

**Dry run:**
```
"eat" -> a1 e1 t1 -> key K1 -> {K1: [eat]}
"tea" -> a1 e1 t1 -> key K1 -> {K1: [eat, tea]}
"tan" -> a1 n1 t1 -> key K2 -> {K1: [...], K2: [tan]}
"ate" -> K1        -> {K1: [eat, tea, ate], K2: [tan]}
"nat" -> K2        -> {K2: [tan, nat]}
"bat" -> a1 b1 t1 -> K3 -> {K3: [bat]}
```

**Complexity:** O(n · k) time with counts (O(n · k log k) with sorting), O(n · k) space.

**Edge cases:** empty string (its own group), a single word, all the same word.

**Why the separator matters:** without `#`, counts `[1, 11]` and `[11, 1]` both join to `"111"`.

---

#### Problem 1.4: Longest Consecutive Sequence
**Statement:** return the length of the longest run of consecutive integers in an unsorted array, in O(n). `[100, 4, 200, 1, 3, 2]` → 4 (`1, 2, 3, 4`).

**Brute force:** sort, then count runs. O(n log n), which breaks the O(n) requirement.

**Optimal idea:** put everything in a set. A number starts a run only if `num - 1` is **not** in the set. From each start, count upward. Every number is visited at most twice (once in the outer loop, once while counting), so it's O(n).

```js
function longestConsecutive(nums) {
  const set = new Set(nums);
  let best = 0;
  for (const num of set) {               // iterate the set, not nums, to skip duplicates
    if (set.has(num - 1)) continue;      // not the start of a run
    let length = 1;
    while (set.has(num + length)) length++;
    best = Math.max(best, length);
  }
  return best;
}
```

**Dry run:** set = `{100, 4, 200, 1, 3, 2}`
```
100: 99 not in set -> start. 101? no. length 1. best 1
4:   3 is in set   -> skip
200: start. length 1
1:   0 not in set  -> start. 2 yes, 3 yes, 4 yes, 5 no. length 4. best 4
3:   skip (2 exists)
2:   skip (1 exists)
```

**Complexity:** O(n) time, O(n) space.

**Edge cases:** empty array → 0; duplicates (`[1, 2, 2, 3]` → 3).

**Trap:** iterating `nums` instead of the set with many duplicates of a run start, e.g. `[1,1,1,...,1,2,3,...]`, repeats the inner count and becomes O(n²).

---

#### Problem 1.5: Product of Array Except Self
**Statement:** return `answer[i]` = the product of all elements except `nums[i]`, **without division**, in O(n). `[1, 2, 3, 4]` → `[24, 12, 8, 6]`.

**Brute force:** for each i, multiply all others. O(n²).

**Why not divide?** Division fails with zeros, and the interviewer forbids it anyway.

**Optimal idea:** `answer[i] = (product of everything left of i) × (product of everything right of i)`. Fill the left products in one pass, then multiply in the right products in a backward pass.

```js
function productExceptSelf(nums) {
  const n = nums.length;
  const answer = new Array(n).fill(1);

  // Pass 1: answer[i] = product of nums[0..i-1]
  let prefix = 1;
  for (let i = 0; i < n; i++) {
    answer[i] = prefix;
    prefix *= nums[i];
  }

  // Pass 2: multiply by the product of nums[i+1..n-1]
  let suffix = 1;
  for (let i = n - 1; i >= 0; i--) {
    answer[i] *= suffix;
    suffix *= nums[i];
  }
  return answer;
}
```

**Dry run:** `[1, 2, 3, 4]`
```
Pass 1 (prefix):  answer = [1, 1, 2, 6]
Pass 2 (suffix):
  i=3: answer[3] = 6*1  = 6,   suffix = 4
  i=2: answer[2] = 2*4  = 8,   suffix = 12
  i=1: answer[1] = 1*12 = 12,  suffix = 24
  i=0: answer[0] = 1*24 = 24
Result: [24, 12, 8, 6]
```

**Complexity:** O(n) time, O(1) extra space (the output array doesn't count).

**Edge cases:** one zero (only that index gets a non-zero product), two zeros (everything is 0), negatives (fine). In JavaScript, a zero product can come out as `-0`; normalize with `|| 0` if the output is compared strictly.

---

### 1B. Two pointers

**In plain words:** two people walk along a row of numbers, one from each end, and move toward each other. Each step, one of them moves based on a simple rule, so the pair never needs to check every combination. Because the array is **sorted**, moving a pointer always moves the sum in a known direction.

**Variants:**
- **Opposite ends** (`left = 0`, `right = n - 1`): pair sums, palindromes, container with most water.
- **Same direction, fast and slow:** remove duplicates in place, move zeroes, linked list cycle.
- **Two arrays:** merging two sorted arrays.

**Walkthrough:** sorted `[1, 3, 4, 6, 9]`, target 10
```
 L           R
[1, 3, 4, 6, 9]  1+9=10  found!

Target 7:
 L           R
[1, 3, 4, 6, 9]  1+9=10 > 7 -> R moves left (sum must get smaller)
 L        R
[1, 3, 4, 6, 9]  1+6=7  found!
```

**Template (opposite ends):**
```js
function twoPointers(arr) {
  let left = 0, right = arr.length - 1;
  while (left < right) {
    if (/* condition met */ false) {
      // record the answer, then move one or both
    } else if (/* need a bigger value */ false) {
      left++;
    } else {
      right--;
    }
  }
}
```

**Template (same direction, write pointer):**
```js
// Remove duplicates from a sorted array in place; return the new length
function removeDuplicates(nums) {
  let write = 0;                        // nums[0..write] are the unique values
  for (let read = 1; read < nums.length; read++) {
    if (nums[read] !== nums[write]) nums[++write] = nums[read];
  }
  return nums.length ? write + 1 : 0;
}
```

---

#### Problem 1.6: Valid Palindrome
**Statement:** ignoring case and non-alphanumeric characters, is the string a palindrome? `"A man, a plan, a canal: Panama"` → true.

**Brute force:** clean the string into a new one, reverse it and compare. O(n) time but O(n) extra space.

**Optimal idea:** two pointers from both ends, skipping characters that aren't letters or digits. O(1) space.

```js
function isPalindrome(s) {
  const isAlnum = (c) => /[a-z0-9]/i.test(c);
  let left = 0, right = s.length - 1;
  while (left < right) {
    while (left < right && !isAlnum(s[left])) left++;
    while (left < right && !isAlnum(s[right])) right--;
    if (s[left].toLowerCase() !== s[right].toLowerCase()) return false;
    left++;
    right--;
  }
  return true;
}
```

**Dry run:** `"race a car"` → cleaned `raceacar`: r=r, a=a, c=c, e≠a → false.

**Complexity:** O(n) time, O(1) space.

**Edge cases:** empty string or only punctuation → true; a single character → true.

**Follow-up (Valid Palindrome II):** "can it be a palindrome after deleting at most one character?" On the first mismatch, try skipping the left character **or** the right one, and check each remaining part with a plain two-pointer check. Still O(n).

---

#### Problem 1.7: Two Sum II (sorted input)
**Statement:** `numbers` is sorted ascending. Return the 1-based indices of two numbers adding to `target`, using O(1) extra space.

```js
function twoSumSorted(numbers, target) {
  let left = 0, right = numbers.length - 1;
  while (left < right) {
    const sum = numbers[left] + numbers[right];
    if (sum === target) return [left + 1, right + 1];
    if (sum < target) left++;   // need bigger: move the small side up
    else right--;               // need smaller: move the big side down
  }
  return [];
}
```

**Why it's correct (say this out loud):** if `numbers[left] + numbers[right] < target`, then `numbers[left]` paired with **any** element at or before `right` is also too small, because those are all ≤ `numbers[right]`. So `numbers[left]` can never be part of the answer and we safely drop it. The same logic applies symmetrically on the right.

**Complexity:** O(n) time, O(1) space.

---

#### Problem 1.8: 3Sum
**Statement:** find all **unique** triplets that sum to 0. `[-1, 0, 1, 2, -1, -4]` → `[[-1, -1, 2], [-1, 0, 1]]`.

**Brute force:** three nested loops plus a set of sorted triplets to remove duplicates. O(n³).

**Optimal idea:** sort. Fix the first number `nums[i]`, then solve Two Sum II on the rest for target `-nums[i]` with two pointers. Skip equal values to avoid duplicate triplets.

```js
function threeSum(nums) {
  nums.sort((a, b) => a - b);
  const result = [];
  for (let i = 0; i < nums.length - 2; i++) {
    if (nums[i] > 0) break;                          // smallest is positive: no zero sum possible
    if (i > 0 && nums[i] === nums[i - 1]) continue;  // skip duplicate first numbers
    let left = i + 1, right = nums.length - 1;
    while (left < right) {
      const sum = nums[i] + nums[left] + nums[right];
      if (sum < 0) left++;
      else if (sum > 0) right--;
      else {
        result.push([nums[i], nums[left], nums[right]]);
        left++;
        right--;
        while (left < right && nums[left] === nums[left - 1]) left++;   // skip duplicate seconds
        while (left < right && nums[right] === nums[right + 1]) right--; // skip duplicate thirds
      }
    }
  }
  return result;
}
```

**Dry run:** sorted `[-4, -1, -1, 0, 1, 2]`
```
i=0 (-4): L=-1, R=2 -> -3 <0 L++ ... every sum < 0, nothing found
i=1 (-1): L=2(-1), R=5(2): -1-1+2 = 0  -> push [-1,-1,2]; L=3, R=4 (no duplicates to skip)
          L=3(0),  R=4(1): -1+0+1 = 0  -> push [-1,0,1];  L=4, R=3 -> stop
i=2 (-1): same as nums[1] -> skip
i=3 (0):  L=1, R=2: 0+1+2 = 3 > 0 R-- -> L == R stop
Result: [[-1,-1,2], [-1,0,1]]
```

**Complexity:** O(n²) time (sorting is O(n log n), dominated by the n × n loop). O(1) extra space apart from the output (sorting may use O(log n) to O(n)).

**Edge cases:** fewer than 3 numbers → `[]`; all zeros `[0,0,0,0]` → `[[0,0,0]]` once (the skips handle it).

**Follow-ups:** 3Sum Closest (track the best `|sum - target|`), 4Sum (another outer loop, O(n³)), kSum (recursion down to 2Sum).

---

#### Problem 1.9: Container With Most Water
**Statement:** `height[i]` is a vertical line at x = i. Pick two lines that, with the x-axis, hold the most water. `[1, 8, 6, 2, 5, 4, 8, 3, 7]` → 49.

**Brute force:** try every pair: `area = min(h[i], h[j]) × (j - i)`. O(n²).

**Optimal idea:** start with the widest container (both ends). The area is limited by the **shorter** line. Moving the taller line inward can only shrink the width without raising the limit, so it never helps. Move the shorter line instead, hoping to find a taller one.

```js
function maxArea(height) {
  let left = 0, right = height.length - 1, best = 0;
  while (left < right) {
    const area = Math.min(height[left], height[right]) * (right - left);
    best = Math.max(best, area);
    if (height[left] < height[right]) left++;
    else right--;
  }
  return best;
}
```

**Dry run (first steps):** `[1, 8, 6, 2, 5, 4, 8, 3, 7]`
```
L=0(1), R=8(7): min 1 × 8 = 8.   best 8.  left shorter -> L=1
L=1(8), R=8(7): min 7 × 7 = 49.  best 49. right shorter -> R=7
L=1(8), R=7(3): 3 × 6 = 18.                R=6
L=1(8), R=6(8): 8 × 5 = 40.                equal -> R=5
... nothing beats 49
```

**Proof in one sentence:** when `h[left] < h[right]`, every container using `left` with a narrower width is at most `h[left] × (smaller width)`, which is less than what we just measured, so `left` can be discarded forever.

**Complexity:** O(n) time, O(1) space.

---

#### Problem 1.10: Trapping Rain Water
**Statement:** given bar heights, how much rain water is trapped? `[0,1,0,2,1,0,1,3,2,1,2,1]` → 6.

**Key insight:** water above bar `i` = `min(tallest bar to its left, tallest bar to its right) - height[i]` (if positive). Water fills up to the lower of the two walls around it.

```
Heights [4, 2, 0, 3, 2, 5]   (# = bar, ~ = water)

level 5:                 #
level 4:  #  ~  ~  ~  ~  #
level 3:  #  ~  ~  #  ~  #
level 2:  #  #  ~  #  #  #
level 1:  #  #  ~  #  #  #
height:   4  2  0  3  2  5
water:    0  2  4  1  2  0   = 9
```

**Brute force:** for each i, scan left and right for the maxima. O(n²).

**Better:** precompute `leftMax[]` and `rightMax[]` arrays. O(n) time, O(n) space.

**Optimal (two pointers, O(1) space):** keep `leftMax` and `rightMax` while moving pointers inward. If `height[left] < height[right]`, the water at `left` is decided by `leftMax` alone: we know there's a bar on the right (`height[right]`) at least as tall as `height[left]`, so the right side is not the limit.

```js
function trap(height) {
  let left = 0, right = height.length - 1;
  let leftMax = 0, rightMax = 0, water = 0;
  while (left < right) {
    if (height[left] < height[right]) {
      leftMax = Math.max(leftMax, height[left]);
      water += leftMax - height[left];
      left++;
    } else {
      rightMax = Math.max(rightMax, height[right]);
      water += rightMax - height[right];
      right--;
    }
  }
  return water;
}
```

**Dry run:** `[4, 2, 0, 3, 2, 5]`
```
L=0(4) R=5(5): 4<5 -> leftMax=4, water += 0,       L=1
L=1(2):        2<5 -> leftMax=4, water += 2  (2),  L=2
L=2(0):        0<5 -> water += 4 (6),              L=3
L=3(3):        3<5 -> water += 1 (7),              L=4
L=4(2):        2<5 -> water += 2 (9),              L=5
L == R stop. Answer 9
```

**Complexity:** O(n) time, O(1) space.

**Edge cases:** fewer than 3 bars → 0; strictly increasing or decreasing → 0.

**Follow-up:** a stack-based solution computes water layer by layer (monotonic decreasing stack). Trapping Rain Water II (2D grid) uses a min-heap from the borders inward.

---

### 1C. Sliding window

**In plain words:** you look at a train through a window that can slide along the track. Instead of re-counting every carriage each time you move, you add the carriage that enters on the right and remove the one that leaves on the left. That turns O(n · k) work into O(n).

**Two kinds:**
- **Fixed size** (window of exactly k): "max sum of any k consecutive elements", "anagrams of p in s".
- **Variable size** (grow and shrink): "longest substring with no repeats", "smallest subarray with sum ≥ target".

**Fixed window walkthrough:** max sum of 3 consecutive in `[2, 1, 5, 1, 3, 2]`
```
[2 1 5] 1 3 2   sum 8
 2 [1 5 1] 3 2  sum 8 - 2 + 1 = 7
 2 1 [5 1 3] 2  sum 7 - 1 + 3 = 9   <- best
 2 1 5 [1 3 2]  sum 9 - 5 + 2 = 6
```

**Variable window walkthrough:** longest substring without repeats in `"abcab"`
```
[a]bcab       grow: {a}            len 1
[ab]cab       grow: {a,b}          len 2
[abc]ab       grow: {a,b,c}        len 3  <- best
a[bca]b       'a' repeats -> shrink from the left until it doesn't
ab[cab]       'b' repeats -> shrink
```

**Template (fixed size k):**
```js
function fixedWindow(arr, k) {
  let windowSum = 0, best = -Infinity;
  for (let right = 0; right < arr.length; right++) {
    windowSum += arr[right];                 // add the entering element
    if (right >= k - 1) {                    // the window is full
      best = Math.max(best, windowSum);
      windowSum -= arr[right - k + 1];       // remove the leaving element
    }
  }
  return best;
}
```

**Template (variable size):**
```js
function variableWindow(s) {
  let left = 0, best = 0;
  const state = new Map();                   // whatever describes the window
  for (let right = 0; right < s.length; right++) {
    // 1. add s[right] to the state
    // 2. while the window is INVALID: remove s[left] from the state, left++
    // 3. the window [left..right] is valid: update best with right - left + 1
  }
  return best;
}
```

**When sliding window works:** the window must be **monotonic**: growing it can only make it "more invalid" (or more valid), and shrinking does the opposite. Sums of **positive** numbers qualify; sums with **negative** numbers don't (use prefix sums, 1D).

---

#### Problem 1.11: Maximum Sum Subarray of Size K (fixed)
Uses the fixed template above. `[2, 1, 5, 1, 3, 2]`, k = 3 → 9. O(n) time, O(1) space. Brute force recomputes each window: O(n · k).

**Edge cases:** `k > n` → no window (return null or throw, ask the interviewer); negatives are fine here because the window size is fixed.

---

#### Problem 1.12: Longest Substring Without Repeating Characters (variable)
**Statement:** `"abcabcbb"` → 3 (`"abc"`). `"bbbbb"` → 1. `"pwwkew"` → 3 (`"wke"`).

**Brute force:** check every substring for duplicates. O(n³), or O(n²) with a set.

**Optimal idea:** variable window. Remember the **last index** of each character. When `s[right]` was seen inside the current window, jump `left` past that earlier occurrence directly (no shrinking one by one).

```js
function lengthOfLongestSubstring(s) {
  const lastIndex = new Map(); // char -> last index seen
  let left = 0, best = 0;
  for (let right = 0; right < s.length; right++) {
    const ch = s[right];
    if (lastIndex.has(ch) && lastIndex.get(ch) >= left) {
      left = lastIndex.get(ch) + 1;          // jump past the duplicate
    }
    lastIndex.set(ch, right);
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

**Dry run:** `"abcabcbb"`
```
r=0 a: left 0, window "a"    best 1
r=1 b: window "ab"           best 2
r=2 c: window "abc"          best 3
r=3 a: last a=0 >= 0 -> left 1, window "bca"   3
r=4 b: last b=1 >= 1 -> left 2, window "cab"   3
r=5 c: last c=2 >= 2 -> left 3, window "abc"   3
r=6 b: last b=4 >= 3 -> left 5, window "cb"    2
r=7 b: last b=6 >= 5 -> left 7, window "b"     1
Answer 3
```

**Why `>= left` matters:** in `"abba"`, at the last `a` its previous index is 0, but `left` is already 2. Without the check, `left` would jump **back** to 1 and the answer would be wrong.

**Complexity:** O(n) time, O(min(n, alphabet)) space.

---

#### Problem 1.13: Longest Repeating Character Replacement
**Statement:** you may replace at most `k` characters. Return the length of the longest substring of one repeated letter you can get. `"AABABBA"`, k = 1 → 4.

**Key insight:** a window is valid if `windowLength - countOfMostFrequentChar ≤ k`. Those are the characters we'd need to replace.

```js
function characterReplacement(s, k) {
  const counts = new Array(26).fill(0);
  let left = 0, maxFreq = 0, best = 0;
  for (let right = 0; right < s.length; right++) {
    const idx = s.charCodeAt(right) - 65;
    counts[idx]++;
    maxFreq = Math.max(maxFreq, counts[idx]);
    // window too big for k replacements: slide it (shrink by one)
    while (right - left + 1 - maxFreq > k) {
      counts[s.charCodeAt(left) - 65]--;
      left++;
    }
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

**Dry run:** `"AABABBA"`, k = 1
```
r=0 A: A1        len1 - 1 = 0 ok   best 1
r=1 A: A2        len2 - 2 = 0      best 2
r=2 B: A2 B1     len3 - 2 = 1      best 3
r=3 A: A3 B1     len4 - 3 = 1      best 4
r=4 B: A3 B2     len5 - 3 = 2 > 1  shrink: remove A -> A2, left 1; len4 - 3 = 1 ok   best 4
r=5 B: A2 B3     len5 - 3 = 2      shrink: remove A -> A1, left 2  len 4
r=6 A: A2 B3     len5 - 3 = 2      shrink: remove B -> B2, left 3  len 4
Answer 4
```

**The subtle trick (great follow-up):** `maxFreq` is never decreased when we shrink, so it can be stale (too high). That's fine: a stale `maxFreq` only keeps the window from shrinking too much, and the answer only improves when a **real** higher frequency appears. The window never reports a length larger than one that was actually valid.

**Complexity:** O(n) time (O(26 · n) if you recompute the max), O(1) space.

---

#### Problem 1.14: Minimum Window Substring (hard, very common)
**Statement:** smallest substring of `s` containing every character of `t` (with counts). `s = "ADOBECODEBANC"`, `t = "ABC"` → `"BANC"`.

**Brute force:** check every substring. O(n² · m) or worse.

**Optimal idea:** variable window. Expand `right` until the window contains everything (`formed === required`), then shrink `left` as far as possible while it's still valid, recording the smallest.

```js
function minWindow(s, t) {
  if (t.length > s.length) return '';
  const need = new Map();
  for (const ch of t) need.set(ch, (need.get(ch) ?? 0) + 1);
  const required = need.size;                // distinct chars that must be satisfied
  const have = new Map();
  let formed = 0;                            // distinct chars currently satisfied
  let left = 0, bestLen = Infinity, bestStart = 0;

  for (let right = 0; right < s.length; right++) {
    const ch = s[right];
    if (need.has(ch)) {
      have.set(ch, (have.get(ch) ?? 0) + 1);
      if (have.get(ch) === need.get(ch)) formed++;
    }
    // shrink while the window is valid
    while (formed === required) {
      if (right - left + 1 < bestLen) {
        bestLen = right - left + 1;
        bestStart = left;
      }
      const out = s[left];
      if (need.has(out)) {
        have.set(out, have.get(out) - 1);
        if (have.get(out) < need.get(out)) formed--;
      }
      left++;
    }
  }
  return bestLen === Infinity ? '' : s.slice(bestStart, bestStart + bestLen);
}
```

**Dry run (key moments):**
```
s = A D O B E C O D E B A N C
    0 1 2 3 4 5 6 7 8 9 10 11 12

Expand right to 5: "ADOBEC" has A, B, C -> valid. best = "ADOBEC" (6)
  shrink: drop A (left 0) -> missing A, invalid. left = 1
Expand right to 10 (the second A): "DOBECODEBA" -> valid (length 10, not better)
  shrink: drop D, O (still valid), drop B (B count 2 -> 1, still valid), drop E
          -> "CODEBA" (5..10), length 6, not better than 6
  drop C -> invalid. left = 6
Expand right to 12 (C): "ODEBANC" -> valid
  shrink: drop O -> "DEBANC" (6), drop D -> "EBANC" (5, best), drop E -> "BANC" (4, best)
  drop B -> invalid
Answer "BANC"
```

**Complexity:** O(|s| + |t|) time, O(|s| + |t|) space for the maps (O(alphabet)).

**Edge cases:** `t` longer than `s` → `""`; duplicates in `t` (`"AA"` needs two A's, which is why we compare counts); case sensitivity.

---

#### Problem 1.15: Permutation in String (fixed window of counts)
**Statement:** does `s2` contain a permutation of `s1`? `s1 = "ab"`, `s2 = "eidbaooo"` → true (`"ba"`).

**Idea:** a window of size `s1.length` slides over `s2`. Keep 26 counts and a `matches` counter (how many of the 26 letters have equal counts), so each slide is O(1).

```js
function checkInclusion(s1, s2) {
  if (s1.length > s2.length) return false;
  const a = new Array(26).fill(0), b = new Array(26).fill(0);
  for (let i = 0; i < s1.length; i++) {
    a[s1.charCodeAt(i) - 97]++;
    b[s2.charCodeAt(i) - 97]++;
  }
  let matches = 0;
  for (let i = 0; i < 26; i++) if (a[i] === b[i]) matches++;

  for (let r = s1.length; r < s2.length; r++) {
    if (matches === 26) return true;
    // add the entering char
    let idx = s2.charCodeAt(r) - 97;
    b[idx]++;
    if (b[idx] === a[idx]) matches++;
    else if (b[idx] === a[idx] + 1) matches--;   // was equal, now one too many
    // remove the leaving char
    idx = s2.charCodeAt(r - s1.length) - 97;
    b[idx]--;
    if (b[idx] === a[idx]) matches++;
    else if (b[idx] === a[idx] - 1) matches--;   // was equal, now one too few
  }
  return matches === 26;
}
```

**Complexity:** O(n) time, O(1) space. The simpler version compares the two 26-count arrays on each slide: O(26 · n), still fine. "Find All Anagrams in a String" is the same code, collecting every start index.

---

### 1D. Prefix sums

**In plain words:** a car's odometer. To know how far you drove between town B and town E, you don't add up every kilometre: you subtract the odometer reading at B from the reading at E. A prefix-sum array is that odometer.

```
nums   =    [3, 1, 4, 1, 5]
prefix = [0, 3, 4, 8, 9, 14]      prefix[i] = sum of nums[0..i-1]

sum(nums[1..3]) = prefix[4] - prefix[1] = 9 - 3 = 6   (1 + 4 + 1)
```

**Template:**
```js
function buildPrefix(nums) {
  const prefix = new Array(nums.length + 1).fill(0);
  for (let i = 0; i < nums.length; i++) prefix[i + 1] = prefix[i] + nums[i];
  return prefix;
}
const rangeSum = (prefix, i, j) => prefix[j + 1] - prefix[i]; // inclusive i..j
```
The extra leading `0` removes the special case for ranges starting at index 0.

---

#### Problem 1.16: Range Sum Query (immutable)
Build the prefix array once in O(n); each query is O(1). Without it, each query is O(n), and with q queries that's O(n · q).

**2D version** (Range Sum Query 2D): `P[r+1][c+1] = grid[r][c] + P[r][c+1] + P[r+1][c] - P[r][c]`, and a rectangle is `P[r2+1][c2+1] - P[r1][c2+1] - P[r2+1][c1] + P[r1][c1]` (inclusion–exclusion: add the big rectangle, subtract the two strips, add back the corner that was subtracted twice).

---

#### Problem 1.17: Subarray Sum Equals K
**Statement:** count the contiguous subarrays whose sum is exactly `k`. Numbers **can be negative**. `[1, 2, 3]`, k = 3 → 2 (`[1,2]` and `[3]`).

**Brute force:** every (i, j) pair with a running sum. O(n²).

**Why not sliding window?** With negatives, growing the window can decrease the sum, so you can't decide whether to grow or shrink.

**Optimal idea:** a subarray `(i, j]` sums to k when `prefix[j] - prefix[i] = k`, i.e. `prefix[i] = prefix[j] - k`. Walk once, and count how many earlier prefixes equal `currentPrefix - k` with a map.

```js
function subarraySum(nums, k) {
  const seen = new Map([[0, 1]]);  // prefix sum -> how many times; the empty prefix is 0
  let prefix = 0, count = 0;
  for (const num of nums) {
    prefix += num;
    count += seen.get(prefix - k) ?? 0;
    seen.set(prefix, (seen.get(prefix) ?? 0) + 1);
  }
  return count;
}
```

**Dry run:** `[1, 2, 3]`, k = 3
```
start: seen {0:1}
num=1: prefix 1, need 1-3=-2 -> 0.  seen {0:1, 1:1}
num=2: prefix 3, need 0  -> +1 (subarray [1,2]).   seen {.., 3:1}
num=3: prefix 6, need 3  -> +1 (subarray [3]).     count 2
```

**Why `{0: 1}` at the start:** it counts subarrays that start at index 0 (where the whole prefix equals k).

**Complexity:** O(n) time, O(n) space.

**Related:** Continuous Subarray Sum (store `prefix % k` and the first index), Contiguous Array (treat 0 as -1, look for equal prefixes), Path Sum III (the same idea on a tree path).

---

### Tricky questions: arrays, two pointers, sliding window, prefix sums

**Q1. Why use `Map` instead of a plain object for hashing in JavaScript?**
`Map` accepts any key type (numbers stay numbers; an object `{}` turns `1` and `"1"` into the same key), has no prototype keys (`obj['constructor']` already exists on `{}`), keeps insertion order, has `.size` in O(1), and is faster for frequent adds and deletes.

**Q2. Is a hash map lookup really O(1)?**
On average, yes. In the worst case (all keys in one bucket, or adversarial keys) it's O(n). Engines also rehash when the table grows, which is O(n) once but O(1) amortized. Say "O(1) average".

**Q3. Two Sum: hash map or sort plus two pointers?**
Hash map: O(n) time, O(n) space, and it keeps the original indices. Sorting: O(n log n) time, O(1) extra space, but you lose the indices unless you sort `[value, index]` pairs. If memory is tight or the input is already sorted, use two pointers.

**Q4. When does sliding window fail?**
When adding an element doesn't move the window's property in one direction, typically sums with negative numbers. Then switch to prefix sums with a hash map (counting) or a monotonic deque (e.g. shortest subarray with sum ≥ K and negatives, LeetCode 862).

**Q5. Sliding Window Maximum (max of every window of size k) in O(n)?**
Keep a **deque of indices** whose values are decreasing. For each new element, pop smaller ones from the back (they can never be the max again), push it, pop the front if it's outside the window, and the front is the window's max. Each index enters and leaves once: O(n).
```js
function maxSlidingWindow(nums, k) {
  const dq = [], res = [];   // dq holds indices; use a head pointer for O(1) front pops
  let head = 0;
  for (let i = 0; i < nums.length; i++) {
    while (dq.length > head && nums[dq[dq.length - 1]] <= nums[i]) dq.pop();
    dq.push(i);
    if (dq[head] <= i - k) head++;           // front left the window
    if (i >= k - 1) res.push(nums[dq[head]]);
  }
  return res;
}
```

**Q6. Move all zeros to the end in place, keeping the order of the others.**
Write pointer: copy each non-zero to `nums[write++]`, then fill the rest with zeros (or swap `nums[read]` with `nums[write]`). O(n), O(1).

**Q7. "Find the duplicate number" in `[1..n]` with n + 1 numbers, O(1) space, without modifying the array?**
Treat `i → nums[i]` as a linked list; the duplicate is where the cycle starts. Use Floyd's algorithm (section 4). O(n) time, O(1) space.

**Q8. Majority element (appears more than n/2 times) in O(1) space?**
Boyer–Moore voting: keep a candidate and a count; same value → count++, different → count--, count 0 → new candidate. The majority survives because it outnumbers all others combined.

**Q9. Why does `[1, 11]` vs `[11, 1]` matter in Group Anagrams?**
Joining counts without a separator gives `"111"` for both, so different words collide into one group. Always use a separator, or use sorted strings.

**Q10. Rotate an array by k in place?**
Reverse the whole array, then reverse the first `k % n` elements, then reverse the rest. O(n), O(1). Example `[1,2,3,4,5]`, k=2 → reverse `[5,4,3,2,1]` → `[4,5]` + `[3,2,1]` reversed → `[4,5,1,2,3]`.

**Q11. Kadane vs prefix sums for maximum subarray?**
Both work. Prefix sums: max of `prefix[j] - min(prefix[i<j])`. Kadane (section 11) is the same idea expressed as "extend the current subarray or start fresh". Both O(n), O(1).

**Q12. Two sum but the input is a stream of numbers and you'll be asked many times?**
Store counts in a map. `add` is O(1); `find(value)` walks the map: O(n) per query. If finds are far more frequent than adds, instead store every pair sum in a set when adding: `add` O(n), `find` O(1). This is a classic trade-off question.

---

## 2. Stack: valid parentheses, monotonic stack, next greater element

### What a stack is
**Last in, first out (LIFO).** Like a pile of plates: you add to the top and take from the top. In JavaScript, an array with `push` and `pop` is a stack (both O(1)).

**In plain words:** a stack is the right tool whenever the **most recent unfinished thing** must be handled first: the last opened bracket must close first, the last function called must return first, the last action is the first one undone.

**Where stacks show up:**
- Matching pairs: brackets, HTML tags.
- Evaluating expressions: Reverse Polish notation, calculators.
- Undo/back history.
- Turning recursion into iteration (DFS, tree traversals).
- **Monotonic stack:** "next greater/smaller element" problems.

---

#### Problem 2.1: Valid Parentheses
**Statement:** a string of `()[]{}` is valid if every opener is closed by the same type in the correct order. `"([]{})"` → true, `"([)]"` → false.

**Brute force:** repeatedly delete `()`, `[]`, `{}` pairs until nothing changes. O(n²).

**Optimal idea:** push openers. On a closer, the top of the stack must be its matching opener.

```js
function isValid(s) {
  const pairs = { ')': '(', ']': '[', '}': '{' };
  const stack = [];
  for (const ch of s) {
    if (ch === '(' || ch === '[' || ch === '{') {
      stack.push(ch);
    } else {
      if (stack.pop() !== pairs[ch]) return false; // empty stack pops undefined -> false
    }
  }
  return stack.length === 0; // leftover openers mean invalid
}
```

**Dry run:** `"([)]"`
```
'(' push  stack ['(']
'[' push  stack ['(', '[']
')' pop '[' but need '(' -> false
```

**Complexity:** O(n) time, O(n) space.

**Edge cases:** empty string → true; odd length → false (quick early exit); only closers `"))"` → false; only openers `"(("` → false (stack not empty).

**Follow-ups:**
- Only one bracket type? Use a counter instead of a stack: O(1) space. Never let it go negative.
- Minimum Remove to Make Valid: push the **indices** of `(`; unmatched `)` and leftover `(` indices get removed.
- Longest Valid Parentheses: stack of indices with a `-1` base; length = `i - stack.top` after each pop.

---

#### Problem 2.2: Evaluate Reverse Polish Notation
**Statement:** evaluate `["2","1","+","3","*"]` → `(2 + 1) * 3` = 9. Division truncates toward zero.

**Idea:** numbers go on the stack. An operator pops two numbers (the **second pop is the left operand**), applies itself, and pushes the result.

```js
function evalRPN(tokens) {
  const stack = [];
  const ops = {
    '+': (a, b) => a + b,
    '-': (a, b) => a - b,
    '*': (a, b) => a * b,
    '/': (a, b) => Math.trunc(a / b),   // truncate toward zero, NOT Math.floor
  };
  for (const t of tokens) {
    if (t in ops) {
      const b = stack.pop();
      const a = stack.pop();
      stack.push(ops[t](a, b));
    } else {
      stack.push(Number(t));
    }
  }
  return stack.pop();
}
```

**Dry run:** `["4","13","5","/","+"]`
```
4        stack [4]
13       stack [4, 13]
5        stack [4, 13, 5]
/        b=5, a=13 -> trunc(2.6)=2 -> [4, 2]
+        b=2, a=4  -> 6 -> [6]
Answer 6
```

**Complexity:** O(n) time, O(n) space.

**Traps:** operand order for `-` and `/`; `Math.floor(-7/2)` is -4 but the expected answer is -3.

---

### 2B. Monotonic stack

**In plain words:** imagine people standing in a line, all facing right, and each person wants to know "who is the first person taller than me to my right?". Walk the line from left to right, keeping a stack of people **still waiting** for their answer. When a tall person arrives, everyone shorter at the top of the stack has found their answer: it's this person. They leave the stack. The stack is always ordered (shortest on top), which is why it's called **monotonic**.

**Why it's O(n):** each element is pushed once and popped once, so the inner `while` loop runs at most n times **in total**, not n times per element.

**Walkthrough:** next greater element for `[2, 1, 2, 4, 3]`
```
i=0 val 2: stack empty -> push                       stack [2]
i=1 val 1: 1 < 2 -> push                             stack [2, 1]
i=2 val 2: 2 > 1 -> answer[1] = 2, pop; 2 > 2? no -> push
                                                     stack [2, 2]
i=3 val 4: 4 > 2 -> answer[2] = 4, pop; 4 > 2 -> answer[0] = 4, pop; push
                                                     stack [4]
i=4 val 3: 3 < 4 -> push                             stack [4, 3]
End: whatever is left has no greater element -> -1
Answer: [4, 2, 4, -1, -1]
```
(The stack holds **indices** in code; values are shown here for readability.)

**Which order to keep:**

| Question | Stack order (bottom → top) | Pop when the new value is... |
|---|---|---|
| Next **greater** element | Decreasing | **greater** than the top |
| Next **smaller** element | Increasing | **smaller** than the top |
| Previous greater/smaller | Same stacks; the answer is whatever is on top **after** popping, before you push | |

**Template:**
```js
// For each index, the index of the next element strictly greater (or -1)
function nextGreaterIndex(nums) {
  const result = new Array(nums.length).fill(-1);
  const stack = []; // indices whose answer is unknown; their values are decreasing
  for (let i = 0; i < nums.length; i++) {
    while (stack.length && nums[stack[stack.length - 1]] < nums[i]) {
      result[stack.pop()] = i;
    }
    stack.push(i);
  }
  return result;
}
```

---

#### Problem 2.3: Daily Temperatures
**Statement:** for each day, how many days until a warmer temperature? `[73,74,75,71,69,72,76,73]` → `[1,1,4,2,1,1,0,0]`.

**Brute force:** for each day, scan forward. O(n²) (all-decreasing input is the worst case).

**Optimal:** the template, storing `i - poppedIndex` instead of the index.

```js
function dailyTemperatures(temps) {
  const answer = new Array(temps.length).fill(0);
  const stack = []; // indices of days still waiting for a warmer day
  for (let i = 0; i < temps.length; i++) {
    while (stack.length && temps[stack[stack.length - 1]] < temps[i]) {
      const prev = stack.pop();
      answer[prev] = i - prev;
    }
    stack.push(i);
  }
  return answer;
}
```

**Dry run:**
```
i0 73: push               stack [0]
i1 74: 74>73 ans[0]=1     stack [1]
i2 75: 75>74 ans[1]=1     stack [2]
i3 71: push               stack [2,3]
i4 69: push               stack [2,3,4]
i5 72: >69 ans[4]=1, >71 ans[3]=2, 75 no   stack [2,5]
i6 76: >72 ans[5]=1, >75 ans[2]=4          stack [6]
i7 73: push               stack [6,7]
Answer [1,1,4,2,1,1,0,0]
```

**Complexity:** O(n) time, O(n) space.

---

#### Problem 2.4: Next Greater Element I and II
**NGE I:** `nums1` is a subset of `nums2`. For each value in `nums1`, find its next greater element in `nums2`. Run the monotonic stack over `nums2` once, store answers in a `Map(value → next greater)`, then look up each `nums1` value. O(n + m).

```js
function nextGreaterElement(nums1, nums2) {
  const next = new Map();
  const stack = [];
  for (const num of nums2) {
    while (stack.length && stack[stack.length - 1] < num) next.set(stack.pop(), num);
    stack.push(num);
  }
  return nums1.map((n) => next.get(n) ?? -1);
}
```

**NGE II (circular array):** `[1, 2, 1]` → `[2, -1, 2]` (the last 1 wraps around to find 2).
**Trick:** loop over the array **twice** (`i` from 0 to 2n - 1, use `i % n`), but only push indices during the first pass.

```js
function nextGreaterElementsCircular(nums) {
  const n = nums.length;
  const result = new Array(n).fill(-1);
  const stack = [];
  for (let i = 0; i < 2 * n; i++) {
    const idx = i % n;
    while (stack.length && nums[stack[stack.length - 1]] < nums[idx]) {
      result[stack.pop()] = nums[idx];
    }
    if (i < n) stack.push(idx);
  }
  return result;
}
```

**Complexity:** O(n) time, O(n) space.

---

#### Problem 2.5: Largest Rectangle in Histogram (hard, classic)
**Statement:** bars of width 1 with given heights. Find the largest rectangle. `[2, 1, 5, 6, 2, 3]` → 10 (heights 5 and 6, width 2).

```
level 6:              #
level 5:           #  #
level 4:           #  #
level 3:           #  #     #
level 2:     #     #  #  #  #
level 1:     #  #  #  #  #  #
height:      2  1  5  6  2  3
                  [=====]   <- height 5 x width 2 = 10
```

**Brute force:** for each bar, expand left and right while bars are at least as tall. O(n²).

**Key insight:** for each bar, the biggest rectangle **using that bar as the shortest** extends left to the first shorter bar and right to the first shorter bar. Those are "previous smaller" and "next smaller", both given by an **increasing** monotonic stack. When a bar is popped, the bar that pops it is its next smaller, and the bar below it on the stack is its previous smaller.

```js
function largestRectangleArea(heights) {
  const stack = []; // indices with increasing heights
  let best = 0;
  for (let i = 0; i <= heights.length; i++) {
    const h = i === heights.length ? 0 : heights[i]; // sentinel 0 flushes the stack at the end
    while (stack.length && heights[stack[stack.length - 1]] > h) {
      const height = heights[stack.pop()];
      // right boundary: i (first smaller on the right)
      // left boundary: the new stack top (first smaller on the left), or -1 if empty
      const left = stack.length ? stack[stack.length - 1] : -1;
      const width = i - left - 1;
      best = Math.max(best, height * width);
    }
    stack.push(i);
  }
  return best;
}
```

**Dry run:** `[2, 1, 5, 6, 2, 3]` plus a sentinel 0
```
i0 h2: push                                 stack [0]
i1 h1: pop 0 (h2): left -1, width 1 -> 2    stack [1]
i2 h5: push                                 stack [1,2]
i3 h6: push                                 stack [1,2,3]
i4 h2: pop 3 (h6): left 2, width 4-2-1=1 -> 6
       pop 2 (h5): left 1, width 4-1-1=2 -> 10  <- best
       h1 < 2 stop, push                    stack [1,4]
i5 h3: push                                 stack [1,4,5]
i6 h0: pop 5 (h3): left 4, width 1 -> 3
       pop 4 (h2): left 1, width 6-1-1=4 -> 8
       pop 1 (h1): left -1, width 6 -> 6
Answer 10
```

**Complexity:** O(n) time, O(n) space.

**Follow-up:** Maximal Rectangle in a binary matrix: build a histogram for each row (`height[c] = row[c] === '1' ? height[c] + 1 : 0`) and run this function on each row. O(rows × cols).

---

### Tricky questions: stack

**Q1. Why is the monotonic stack O(n) when it has a nested `while` loop?**
Count the work per element instead of per loop: each index is pushed exactly once and popped at most once. Total pushes plus pops ≤ 2n, so all the `while` iterations together are O(n).

**Q2. Should the comparison be `<` or `<=`?**
It decides how **equal** values are treated. For "next strictly greater", pop on `<`. For "next greater or equal", pop on `<=`. In problems that count subarrays (Sum of Subarray Minimums), use strict on one side and non-strict on the other so equal values aren't counted twice.

**Q3. Online Stock Span: for each new price, how many consecutive days (including today) was the price ≤ today's?**
Keep a stack of `[price, span]` pairs. While the top price ≤ today, pop it and add its span to today's span. Push `[price, span]`. O(1) amortized per call.

**Q4. Remove K Digits to make the smallest number?**
Greedy plus a monotonic **increasing** stack: while k > 0 and the top digit > the current digit, pop (removing a bigger digit earlier in the number helps most). Then remove from the end if k is left, and strip leading zeros. `"1432219"`, k=3 → `"1219"`.

**Q5. Asteroid Collision?**
A stack of survivors. A left-moving asteroid (negative) collides with right-moving tops: pop smaller ones, destroy both if equal, or die if the top is bigger. O(n).

**Q6. Implement a queue with two stacks.**
`inStack` takes pushes. On `pop`/`peek`, if `outStack` is empty, move everything from `inStack` to `outStack` (this reverses the order). Each element moves at most once, so every operation is O(1) amortized.

**Q7. Basic Calculator with `+ - ( )`?**
Keep `result`, `sign` and a stack. On `(`, push the current result and sign and reset them. On `)`, pop the sign and the earlier result and combine: `result = prevResult + prevSign * result`. O(n).

**Q8. Decode String `"3[a2[c]]"` → `"accaccacc"`?**
Two stacks (counts and partial strings). On `[`, push the current count and string and reset. On `]`, pop and do `prev + current.repeat(count)`. O(output length).

---

## 3. Binary search, including binary search on the answer

### The idea
**In plain words:** the "guess my number between 1 and 100" game. You guess 50; "higher"; you guess 75; "lower"; 62... Each guess throws away half of what's left, so 100 numbers need at most 7 guesses, and a billion need about 30. That's **O(log n)**.

**What binary search really needs:** not necessarily a sorted array, but a **monotonic condition**: something that is `false, false, ..., false, true, true, ..., true` across the search space. Binary search finds where the switch happens.

```
index:     0     1     2     3     4     5     6
value:     1     3     5     7     9    11    13
x >= 7?    F     F     F     T     T     T     T
                             ^ first true = the answer
```

### The two templates (memorize these)

**Template 1: find an exact value** (closed range `[lo, hi]`):
```js
function binarySearch(nums, target) {
  let lo = 0, hi = nums.length - 1;
  while (lo <= hi) {                 // <= because [lo, hi] is still a valid range when lo == hi
    const mid = lo + ((hi - lo) >> 1);
    if (nums[mid] === target) return mid;
    if (nums[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return -1;                         // lo is now where target WOULD be inserted
}
```

**Template 2: find the first index where a condition is true** (lower bound, half-open `[lo, hi)`):
```js
// Returns the first index in [lo, hi) where ok(i) is true, or hi if none
function firstTrue(lo, hi, ok) {
  while (lo < hi) {
    const mid = lo + ((hi - lo) >> 1);
    if (ok(mid)) hi = mid;           // mid might be the answer: keep it
    else lo = mid + 1;               // mid is definitely not the answer
  }
  return lo;
}

// lowerBound: first index with nums[i] >= target
const lowerBound = (nums, t) => firstTrue(0, nums.length, (i) => nums[i] >= t);
// upperBound: first index with nums[i] > target
const upperBound = (nums, t) => firstTrue(0, nums.length, (i) => nums[i] > t);
```

**Template 2 is the one to use for almost everything** (first/last position, insert position, binary search on the answer). Its loop always terminates because the range shrinks every step (`hi = mid` with `mid < hi`, or `lo = mid + 1`).

**Walkthrough of Template 1:** find 9 in `[1, 3, 5, 7, 9, 11, 13]`
```
lo=0 hi=6 mid=3 (7)  7 < 9  -> lo=4
lo=4 hi=6 mid=5 (11) 11 > 9 -> hi=4
lo=4 hi=4 mid=4 (9)  found at 4
```

**The three bugs to avoid:**
1. `while (lo < hi)` with `hi = mid - 1` (mixing the templates) skips elements.
2. `lo = mid` (instead of `mid + 1`) with a floor `mid` causes an **infinite loop** when `hi = lo + 1`.
3. Overflow of `(lo + hi) / 2` in Java/C++. In JavaScript numbers don't overflow at 2³¹, but `lo + ((hi - lo) >> 1)` is the habit interviewers like to see. (Careful: `>> 1` works only for values below 2³¹; use `Math.floor` for bigger ranges.)

---

#### Problem 3.1: First and Last Position of an Element
**Statement:** sorted `nums` with duplicates. Return `[first, last]` index of `target`, or `[-1, -1]`, in O(log n). `[5,7,7,8,8,10]`, 8 → `[3, 4]`.

**Brute force:** linear scan. O(n). Finding one 8 with binary search and then walking left and right is O(n) in the worst case (all 8s).

```js
function searchRange(nums, target) {
  const first = lowerBound(nums, target);
  if (first === nums.length || nums[first] !== target) return [-1, -1];
  const last = upperBound(nums, target) - 1;
  return [first, last];
}
```

**Dry run:** lowerBound(8) on `[5,7,7,8,8,10]`
```
lo=0 hi=6 mid=3 (8 >= 8 true)  hi=3
lo=0 hi=3 mid=1 (7 false)      lo=2
lo=2 hi=3 mid=2 (7 false)      lo=3
-> 3.   upperBound(8) -> 5, so last = 4.   Answer [3, 4]
```

**Complexity:** O(log n) time, O(1) space.

**Bonus:** "count occurrences of x" = `upperBound(x) - lowerBound(x)`. "Search insert position" = `lowerBound(target)`.

---

#### Problem 3.2: Search in Rotated Sorted Array
**Statement:** a sorted array rotated at an unknown pivot (`[4,5,6,7,0,1,2]`), distinct values. Find `target` in O(log n).

**Key insight:** cut the array in the middle, and **at least one half is always sorted**. Check whether the target lies inside the sorted half's range; if yes, search there, otherwise search the other half.

```
[4, 5, 6, 7, 0, 1, 2]
 lo       mid      hi
 4 <= 7, so the LEFT half [4..7] is sorted.
```

```js
function searchRotated(nums, target) {
  let lo = 0, hi = nums.length - 1;
  while (lo <= hi) {
    const mid = lo + ((hi - lo) >> 1);
    if (nums[mid] === target) return mid;
    if (nums[lo] <= nums[mid]) {
      // left half [lo..mid] is sorted
      if (nums[lo] <= target && target < nums[mid]) hi = mid - 1;
      else lo = mid + 1;
    } else {
      // right half [mid..hi] is sorted
      if (nums[mid] < target && target <= nums[hi]) lo = mid + 1;
      else hi = mid - 1;
    }
  }
  return -1;
}
```

**Dry run:** target 0
```
lo0 hi6 mid3 (7): left [4..7] sorted; 0 not in [4,7) -> lo=4
lo4 hi6 mid5 (1): nums[4]=0 <= 1 so left [0..1] sorted; 0 in [0,1) -> hi=4
lo4 hi4 mid4 (0): found -> 4
```

**Complexity:** O(log n) time, O(1) space.

**Why `<=` in `nums[lo] <= nums[mid]`:** when `lo === mid` (two elements left), the left "half" is the single element `nums[lo]`, which is sorted.

**Follow-up with duplicates (Search in Rotated Sorted Array II):** when `nums[lo] === nums[mid] === nums[hi]`, you can't tell which half is sorted, so shrink with `lo++, hi--`. Worst case becomes O(n) (e.g. `[1,1,1,1,1,2,1]`).

---

#### Problem 3.3: Find Minimum in Rotated Sorted Array
**Statement:** `[3, 4, 5, 1, 2]` → 1. O(log n).

**Idea:** compare `mid` with `hi`. If `nums[mid] > nums[hi]`, the drop (the minimum) is to the right of mid. Otherwise mid itself could be the minimum, so keep it (`hi = mid`). This is Template 2 with the condition "`nums[i] <= nums[last]`".

```js
function findMin(nums) {
  let lo = 0, hi = nums.length - 1;
  while (lo < hi) {
    const mid = lo + ((hi - lo) >> 1);
    if (nums[mid] > nums[hi]) lo = mid + 1; // min is strictly right of mid
    else hi = mid;                          // mid could be the min
  }
  return nums[lo];
}
```

**Dry run:** `[3, 4, 5, 1, 2]`
```
lo0 hi4 mid2 (5) > 2 -> lo=3
lo3 hi4 mid3 (1) <= 2 -> hi=3
lo == hi -> nums[3] = 1
```

**Why compare with `hi` and not `lo`?** For a non-rotated array `[1,2,3,4,5]`, `nums[mid] > nums[lo]` is true but the minimum is on the left, so comparing with `lo` needs a special case. Comparing with `hi` works for both.

**Complexity:** O(log n) time, O(1) space.

---

#### Problem 3.4: Search a 2D Matrix
**Statement:** each row is sorted and the first value of a row is greater than the last value of the previous row. Is `target` in the matrix?

**Idea:** it's really one sorted array of length `rows × cols`. Map index `k` to `matrix[Math.floor(k / cols)][k % cols]`.

```js
function searchMatrix(matrix, target) {
  const rows = matrix.length, cols = matrix[0].length;
  let lo = 0, hi = rows * cols - 1;
  while (lo <= hi) {
    const mid = lo + ((hi - lo) >> 1);
    const value = matrix[Math.floor(mid / cols)][mid % cols];
    if (value === target) return true;
    if (value < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return false;
}
```

**Complexity:** O(log(rows · cols)) time, O(1) space.

**Follow-up (Search a 2D Matrix II):** rows and columns are sorted, but rows don't continue each other. Start at the **top-right** corner: too big → move left; too small → move down. O(rows + cols). (The top-right works because moving left decreases and moving down increases, so every step removes a row or a column.)

---

### 3B. Binary search on the answer

**In plain words:** sometimes you're not searching an array at all; you're searching for **the smallest (or largest) value that works**. If you can quickly check "does value X work?", and the answer is monotonic (if X works, then every bigger X works too), you can binary-search X.

**Example:** "What's the minimum speed to finish all bananas in h hours?" If speed 4 works, speed 5 also works. So the speeds look like `F F F T T T T...` and we want the first T.

**Recipe:**
1. Find the range of possible answers `[lo, hi]` (the smallest and largest that could make sense).
2. Write `feasible(x)`: can we do it with x? Usually a greedy O(n) simulation.
3. Binary search for the first `x` where `feasible(x)` is true.
4. Complexity: O(n · log(range)).

**Template:**
```js
function minimizeAnswer(lo, hi, feasible) {
  while (lo < hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (feasible(mid)) hi = mid;   // works: try smaller
    else lo = mid + 1;             // doesn't work: need bigger
  }
  return lo;
}
```
For "maximize the answer" (the last true in `T T T F F`), use `mid = lo + Math.ceil((hi - lo) / 2)` and `if (feasible(mid)) lo = mid; else hi = mid - 1;`. The ceiling avoids an infinite loop when `hi = lo + 1`.

**Phrases that signal it:** "minimize the maximum", "maximize the minimum", "minimum capacity/speed/time such that...", "at most k days/groups/splits".

---

#### Problem 3.5: Koko Eating Bananas
**Statement:** piles of bananas; Koko eats at speed k per hour, one pile at a time (if a pile has fewer than k, she finishes it and waits for the next hour). Minimum k to finish in h hours? `piles = [3, 6, 7, 11]`, h = 8 → 4.

**Brute force:** try k = 1, 2, 3, ... up to max(piles). O(max · n).

**Optimal:** the answer is in `[1, max(piles)]` (at max speed, every pile takes 1 hour). `hours(k) = Σ ceil(pile / k)`, which only decreases as k grows: monotonic.

```js
function minEatingSpeed(piles, h) {
  const hoursAt = (k) => piles.reduce((sum, p) => sum + Math.ceil(p / k), 0);
  let lo = 1, hi = piles.reduce((a, b) => Math.max(a, b));
  while (lo < hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (hoursAt(mid) <= h) hi = mid;   // fast enough, try slower
    else lo = mid + 1;
  }
  return lo;
}
```

**Dry run:** `[3, 6, 7, 11]`, h = 8
```
lo1 hi11 mid6: 1+1+2+2 = 6 <= 8 -> hi=6
lo1 hi6  mid3: 1+2+3+4 = 10 > 8 -> lo=4
lo4 hi6  mid5: 1+2+2+3 = 8 <= 8 -> hi=5
lo4 hi5  mid4: 1+2+2+3 = 8 <= 8 -> hi=4
lo == hi = 4
```

**Complexity:** O(n · log(max pile)) time, O(1) space.

**JavaScript trap:** `Math.max(...piles)` throws "Maximum call stack size exceeded" for arrays of a few hundred thousand elements, which is why the code uses `reduce`.

---

#### Problem 3.6: Capacity to Ship Packages Within D Days
**Statement:** ship packages **in the given order**; each day, load as many as fit under the capacity. Minimum capacity to ship everything in `days` days? `weights = [1..10]`, days = 5 → 15.

**Range:** `lo = max(weights)` (the heaviest package must fit), `hi = sum(weights)` (everything in one day).

```js
function shipWithinDays(weights, days) {
  const daysNeeded = (cap) => {
    let d = 1, load = 0;
    for (const w of weights) {
      if (load + w > cap) { d++; load = 0; }  // start a new day
      load += w;
    }
    return d;
  };
  let lo = weights.reduce((a, b) => Math.max(a, b));
  let hi = weights.reduce((a, b) => a + b, 0);
  while (lo < hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (daysNeeded(mid) <= days) hi = mid;
    else lo = mid + 1;
  }
  return lo;
}
```

**Check the answer:** capacity 15 → `[1,2,3,4,5] [6,7] [8] [9] [10]` = 5 days ✓. Capacity 14 → `[1,2,3,4] [5,6] [7] [8] [9] [10]` = 6 days ✗. So 15 is the minimum.

**Complexity:** O(n · log(sum)) time, O(1) space.

**Same pattern:** Split Array Largest Sum (identical code: "split into k subarrays, minimize the largest sum"), Magnetic Force Between Two Balls (maximize the minimum distance), Minimum Days to Make m Bouquets, Aggressive Cows.

---

### Tricky questions: binary search

**Q1. `while (lo < hi)` or `while (lo <= hi)`?**
`lo <= hi` goes with a closed range `[lo, hi]` and `hi = mid - 1`, and is for "find exactly this value". `lo < hi` goes with `hi = mid` and ends with `lo === hi` pointing at the answer, and is for "find the first index where...". Pick one per problem and keep the updates consistent with it.

**Q2. Integer square root of x without `Math.sqrt`?**
Search for the **last** `m` with `m * m <= x`. Use the "maximize" template with a ceiling mid:
```js
function mySqrt(x) {
  let lo = 0, hi = x;
  while (lo < hi) {
    const mid = lo + Math.ceil((hi - lo) / 2);
    if (mid * mid <= x) lo = mid; else hi = mid - 1;
  }
  return lo;
}
```
With a floor mid, `lo = 1, hi = 2` gives `mid = 1`, `lo = 1` forever: an infinite loop.

**Q3. Find a peak element (greater than its neighbours) in O(log n) in an unsorted array?**
Compare `nums[mid]` with `nums[mid + 1]`. If `nums[mid] < nums[mid + 1]`, you're on an uphill slope, so a peak exists to the right (`lo = mid + 1`). Otherwise a peak is at mid or to its left (`hi = mid`). It works because `nums[-1]` and `nums[n]` are treated as -∞, so climbing always reaches a peak.

**Q4. Median of two sorted arrays in O(log(min(m, n)))?** (A hard one that senior candidates get.)
Binary-search how many elements to take from the smaller array (`i`); the rest of the left half comes from the other (`j = half - i`). The split is right when `aLeft ≤ bRight` and `bLeft ≤ aRight`. Then the median comes from the max of the left sides and the min of the right sides.
```js
function findMedianSortedArrays(a, b) {
  if (a.length > b.length) [a, b] = [b, a];          // search the smaller array
  const m = a.length, n = b.length, half = (m + n + 1) >> 1;
  let lo = 0, hi = m;
  while (lo <= hi) {
    const i = (lo + hi) >> 1, j = half - i;
    const aLeft = i > 0 ? a[i - 1] : -Infinity, aRight = i < m ? a[i] : Infinity;
    const bLeft = j > 0 ? b[j - 1] : -Infinity, bRight = j < n ? b[j] : Infinity;
    if (aLeft <= bRight && bLeft <= aRight) {
      return (m + n) % 2
        ? Math.max(aLeft, bLeft)
        : (Math.max(aLeft, bLeft) + Math.min(aRight, bRight)) / 2;
    }
    if (aLeft > bRight) hi = i - 1;  // took too many from a
    else lo = i + 1;                 // took too few from a
  }
}
```

**Q5. Binary search on a sorted array of unknown size (a stream or an API with no length)?**
Exponential search: check index 1, 2, 4, 8... until the value is ≥ target (or out of range), then binary-search between the last two checkpoints. O(log p) where p is the target's position.

**Q6. Why is binary search O(log n) and not O(n/2)?**
Each step halves the range: n → n/2 → n/4 → ... → 1. The number of halvings is log₂ n. O(n/2) would be removing half once, not repeatedly.

**Q7. Can you binary-search a linked list?**
Technically yes, but finding the middle is O(n), so it's O(n log n) overall, worse than a linear scan. That's why sorted linked structures that need fast search use skip lists or balanced trees.

**Q8. Kth smallest element in a sorted matrix?**
Binary search on the **value** (between `matrix[0][0]` and `matrix[n-1][n-1]`): count how many elements are ≤ mid using the staircase walk (O(n)), and find the smallest value with count ≥ k. O(n log(range)). The alternative is a min-heap of row heads: O(k log n).

---
