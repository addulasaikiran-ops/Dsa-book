# THE COMPLETE DSA HANDBOOK

## Java Edition \| B.Tech CSE \| SDE & Product-Based Company Preparation

**Prepared as a practical learning textbook for a B.Tech CSE student
graduating in 2028.**

**Primary language:** Java\
**Goal:** Build strong problem-solving ability for Software Development
Engineer (SDE), Full-Stack Developer and product-company interviews.

------------------------------------------------------------------------

## How to use this book

This is a learning path, not a book to read passively. For every topic:

1.  Understand the idea in your own words.
2.  Trace the example by hand.
3.  Implement the basic version without looking.
4.  Learn the standard Java pattern.
5.  Solve the listed problems in increasing difficulty.
6.  Revisit failed problems after 2, 7 and 21 days.

Do not measure progress by how many solutions you have copied. Measure
it by whether you can recognize a pattern, explain why it works,
implement it and analyze its complexity.

### Suggested weekly rhythm

With roughly two hours on weekdays and three hours on weekend days:

-   **Weekdays:** 25 minutes learning, 70 minutes solving, 15 minutes
    reviewing mistakes, 10 minutes complexity analysis.
-   **Weekend:** one longer problem-solving session, one timed contest
    or mock interview, and revision.
-   Keep a mistake log with: problem, missed observation, wrong
    approach, corrected pattern, and revisit date.

### What "complete DSA" means for placements

No single book can contain every possible algorithm or every LeetCode
question. This handbook covers the core foundations and the broad set of
patterns commonly tested in software interviews. Some advanced topics
are included as awareness or stretch goals. Learn the core chapters
deeply before chasing obscure algorithms.

------------------------------------------------------------------------

# PART I --- FOUNDATIONS

# Chapter 1. What are Data Structures and Algorithms?

A **data structure** is a way to organize and store data so that
operations can be performed efficiently.

An **algorithm** is a finite sequence of steps that solves a problem.

Example: To find a student's roll number in a list: - If the list is
unsorted, inspect elements one by one: linear search. - If the list is
sorted, repeatedly eliminate half the search range: binary search.

The same task can have different algorithms with different performance.

### Common operations

-   Access: read an element.
-   Search: find an element.
-   Insert: add an element.
-   Delete: remove an element.
-   Update: change a value.
-   Traverse: visit all elements.

### Abstract data types

An abstract data type (ADT) describes what operations are available, not
how they are implemented. A stack supports `push`, `pop` and `peek`; it
may be implemented using an array or linked list.

### Choosing a data structure

Ask: 1. Do I need fast access by index? Consider an array or
`ArrayList`. 2. Do I need fast membership checks? Consider `HashSet`. 3.
Do I need key-value lookup? Consider `HashMap`. 4. Do I need
first-in-first-out processing? Use a queue. 5. Do I need
last-in-first-out processing? Use a stack. 6. Do I need ordered
minimum/maximum retrieval? Consider a heap or balanced tree. 7. Do I
need relationships between entities? Use a graph.

------------------------------------------------------------------------

# Chapter 2. Java Essentials for DSA

You do not need to master every Java feature before starting DSA. You do
need to be comfortable with the following.

## 2.1 Primitive types and variables

``` java
int age = 20;
long largeNumber = 9_000_000_000L;
double average = 8.5;
char grade = 'A';
boolean found = false;
```

Use `long` when a calculation may exceed the `int` range. Java `int` is
a signed 32-bit integer; `long` is signed 64-bit.

## 2.2 Conditions and loops

``` java
if (x > 0) {
    System.out.println("positive");
} else if (x < 0) {
    System.out.println("negative");
} else {
    System.out.println("zero");
}

for (int i = 0; i < n; i++) {
    System.out.println(i);
}

int i = 0;
while (i < n) {
    i++;
}
```

Be precise about loop boundaries. For an array of length `n`, valid
indices are `0` through `n - 1`.

## 2.3 Methods

``` java
static int square(int x) {
    return x * x;
}
```

A good helper method should do one clear job. Use methods to separate
input handling, algorithm logic and output.

## 2.4 Arrays

``` java
int[] nums = {4, 2, 7, 1};
System.out.println(nums[0]); // 4
System.out.println(nums.length); // 4
```

Arrays have fixed length. Access by index is O(1). Searching an unsorted
array is O(n).

## 2.5 Strings

Java strings are immutable. Operations that appear to modify a string
create another string.

``` java
String s = "hello";
char ch = s.charAt(1);       // e
int n = s.length();
String part = s.substring(1, 4); // ell
```

For repeated modifications, use `StringBuilder`:

``` java
StringBuilder sb = new StringBuilder();
sb.append("data");
sb.append(" structures");
String result = sb.toString();
```

Common string tools: - `charAt(i)`, `length()`,
`substring(start, end)` - `equals()` for content comparison; do not use
`==` for string content. - `toCharArray()` - `StringBuilder.reverse()` -
`Arrays.sort(charArray)`

## 2.6 Collections you must know

``` java
import java.util.*;

ArrayList<Integer> list = new ArrayList<>();
list.add(10);
list.get(0);
list.remove(list.size() - 1);

HashMap<String, Integer> map = new HashMap<>();
map.put("apple", 3);
int count = map.getOrDefault("apple", 0);

HashSet<Integer> set = new HashSet<>();
set.add(5);
boolean exists = set.contains(5);

Deque<Integer> stack = new ArrayDeque<>();
stack.push(10);
int top = stack.pop();

Queue<Integer> queue = new ArrayDeque<>();
queue.offer(10);
int front = queue.poll();

PriorityQueue<Integer> minHeap = new PriorityQueue<>();
minHeap.offer(7);
minHeap.offer(2);
int smallest = minHeap.poll();

PriorityQueue<Integer> maxHeap =
    new PriorityQueue<>(Collections.reverseOrder());
```

Know the difference: - `ArrayList`: dynamic array. - `LinkedList`:
doubly linked list; usually not the default choice for interview code. -
`HashMap`: key-value mapping, average O(1) basic operations. -
`HashSet`: unique values, average O(1) membership. - `TreeMap` /
`TreeSet`: sorted keys/elements, O(log n) operations. - `ArrayDeque`:
efficient stack/queue implementation. - `PriorityQueue`: heap; `peek`
O(1), insertion/removal O(log n).

## 2.7 Sorting arrays

``` java
Arrays.sort(nums); // ascending
Arrays.sort(names); // natural order
```

For objects, use a comparator:

``` java
Arrays.sort(intervals,
    (a, b) -> Integer.compare(a[0], b[0]));
```

Prefer `Integer.compare(a, b)` over `a - b` because subtraction can
overflow.

## 2.8 Input and output

For many coding platforms, the method signature is supplied and you
should not write `main`. For standalone Java programs, `Scanner` is easy
but can be slow for large input. Learn `BufferedReader` and
`StringTokenizer` when competitive-programming input speed matters.

### Java interview checklist

-   [ ] Arrays, strings and loops
-   [ ] Methods and recursion
-   [ ] Classes and objects
-   [ ] `ArrayList`, `HashMap`, `HashSet`
-   [ ] `Deque`, `Queue`, `PriorityQueue`
-   [ ] Sorting and comparators
-   [ ] `StringBuilder`
-   [ ] `equals()` vs `==`
-   [ ] `int` vs `long`
-   [ ] Null checks and array bounds

------------------------------------------------------------------------

# Chapter 3. Complexity Analysis --- Big O

Complexity describes how resource use grows as input size grows.

## 3.1 Time complexity

Common growth rates, from generally better to worse:

  Complexity   Name           Typical example
  ------------ -------------- ------------------------------
  O(1)         Constant       Array index access
  O(log n)     Logarithmic    Binary search
  O(n)         Linear         One array traversal
  O(n log n)   Linearithmic   Efficient comparison sorting
  O(n²)        Quadratic      Two nested loops over n
  O(n³)        Cubic          Three nested loops
  O(2ⁿ)        Exponential    Enumerating all subsets
  O(n!)        Factorial      Enumerating all permutations

Big O focuses on growth, not exact seconds. Ignore constant factors and
lower-order terms when describing asymptotic growth: `3n² + 5n + 8` is
O(n²).

## 3.2 Examples

``` java
// O(1)
int first = nums[0];

// O(n)
for (int x : nums) {
    System.out.println(x);
}

// O(n^2)
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        // constant work
    }
}

// O(log n)
while (n > 1) {
    n /= 2;
}
```

Two consecutive loops of n iterations are O(n + n) = O(n), not O(n²).

A loop that halves the search space each time is usually O(log n).

## 3.3 Space complexity

-   **Input space:** memory occupied by input.
-   **Auxiliary space:** extra memory used by the algorithm.
-   Recursion uses call-stack space.
-   A recursive depth of n may use O(n) stack space.

Always state what you are counting. An algorithm that sorts an array in
place may use O(1) or O(log n) auxiliary space depending on the sorting
implementation.

## 3.4 Best, average and worst case

Linear search: - Best: first element matches, O(1). - Worst: last
element or absent, O(n). - Average: O(n) under ordinary assumptions.

Hash tables often have average O(1) operations, but do not claim every
operation is guaranteed O(1).

## 3.5 Recurrence intuition

For divide-and-conquer: - Binary search: `T(n) = T(n/2) + O(1)` → O(log
n). - Merge sort: `T(n) = 2T(n/2) + O(n)` → O(n log n).

Learn the Master Theorem later if needed, but first understand the
recursion tree and work per level.

### Practice

-   LeetCode 1480 --- Running Sum of 1d Array
-   LeetCode 1672 --- Richest Customer Wealth
-   LeetCode 1920 --- Build Array from Permutation
-   LeetCode 704 --- Binary Search

------------------------------------------------------------------------

# PART II --- CORE DATA STRUCTURES

# Chapter 4. Arrays

An array stores elements in contiguous indexed positions. Index access
is O(1), but inserting or deleting in the middle requires shifting
elements and is O(n).

## 4.1 Traversal

``` java
for (int i = 0; i < nums.length; i++) {
    System.out.println(nums[i]);
}
```

## 4.2 Find minimum and maximum

``` java
int min = nums[0];
int max = nums[0];

for (int x : nums) {
    min = Math.min(min, x);
    max = Math.max(max, x);
}
```

Assume the array is non-empty, or handle the empty case.

## 4.3 Reverse an array

``` java
int left = 0, right = nums.length - 1;
while (left < right) {
    int temp = nums[left];
    nums[left] = nums[right];
    nums[right] = temp;
    left++;
    right--;
}
```

Time O(n), auxiliary space O(1).

## 4.4 Prefix sums

A prefix sum lets you answer range-sum queries quickly.

Define `prefix[i]` as the sum of elements from index 0 through i.

``` java
int[] prefix = new int[nums.length];
prefix[0] = nums[0];

for (int i = 1; i < nums.length; i++) {
    prefix[i] = prefix[i - 1] + nums[i];
}

// Sum from l to r, inclusive:
int sum = prefix[r] - (l > 0 ? prefix[l - 1] : 0);
```

Build O(n), each range query O(1), extra space O(n). Use `long` if sums
may overflow `int`.

## 4.5 Difference arrays

For many range increment operations, a difference array avoids updating
every element in each range. To add `v` to `[l, r]`, do `diff[l] += v`
and, if `r + 1` exists, `diff[r + 1] -= v`. Take a prefix sum at the end
to reconstruct values.

## 4.6 Kadane's algorithm --- maximum subarray

Find the largest sum of a contiguous non-empty subarray.

``` java
int current = nums[0];
int best = nums[0];

for (int i = 1; i < nums.length; i++) {
    current = Math.max(nums[i], current + nums[i]);
    best = Math.max(best, current);
}
```

At each index, either start a new subarray here or extend the previous
one. Time O(n), space O(1). Initializing from the first element
correctly handles all-negative arrays.

## 4.7 Other array patterns

-   Two pointers: move two indices based on a condition.
-   Sliding window: maintain a contiguous range.
-   Hashing: record frequencies or previously seen values.
-   Sorting: simplify ordering or pair relationships.
-   Binary search: exploit sorted or monotonic structure.

### LeetCode practice

**Easy** - 1 Two Sum - 26 Remove Duplicates from Sorted Array - 27
Remove Element - 88 Merge Sorted Array - 121 Best Time to Buy and Sell
Stock - 136 Single Number - 169 Majority Element - 217 Contains
Duplicate - 283 Move Zeroes - 448 Find All Numbers Disappeared in an
Array

**Medium** - 11 Container With Most Water - 15 3Sum - 31 Next
Permutation - 33 Search in Rotated Sorted Array - 53 Maximum Subarray -
56 Merge Intervals - 128 Longest Consecutive Sequence - 238 Product of
Array Except Self - 287 Find the Duplicate Number - 560 Subarray Sum
Equals K

------------------------------------------------------------------------

# Chapter 5. Strings

A string is a sequence of characters. Many string questions are array
questions with character-specific rules.

## 5.1 Frequency counting

For lowercase English letters:

``` java
int[] freq = new int[26];
for (char c : s.toCharArray()) {
    freq[c - 'a']++;
}
```

For general Unicode text, Java `char` is a UTF-16 code unit, not always
a complete Unicode code point. Most interview questions explicitly
constrain the alphabet.

## 5.2 Palindrome

A palindrome reads the same forward and backward.

``` java
boolean isPalindrome(String s) {
    int l = 0, r = s.length() - 1;
    while (l < r) {
        if (s.charAt(l) != s.charAt(r)) return false;
        l++;
        r--;
    }
    return true;
}
```

For problems that ignore punctuation and case, normalize or skip
non-alphanumeric characters as specified.

## 5.3 Anagrams

Two strings are anagrams if they contain the same characters with the
same frequencies. Use a frequency array when the alphabet is limited;
otherwise use a map or sorting.

## 5.4 String building

Repeated concatenation in a loop can create many intermediate strings.
Use `StringBuilder` for efficient construction.

## 5.5 Substring vs subsequence

-   Substring: contiguous characters.
-   Subsequence: characters in original relative order, but not
    necessarily contiguous.

This distinction is central to string DP problems.

### LeetCode practice

-   14 Longest Common Prefix
-   20 Valid Parentheses
-   49 Group Anagrams
-   125 Valid Palindrome
-   242 Valid Anagram
-   3 Longest Substring Without Repeating Characters
-   5 Longest Palindromic Substring
-   151 Reverse Words in a String
-   424 Longest Repeating Character Replacement
-   438 Find All Anagrams in a String
-   567 Permutation in String
-   76 Minimum Window Substring
-   139 Word Break
-   72 Edit Distance

------------------------------------------------------------------------

# Chapter 6. Searching and Binary Search

## 6.1 Linear search

Inspect every element until a match is found. O(n) time, O(1) extra
space.

## 6.2 Binary search

Binary search requires sorted data or a monotonic yes/no condition.

``` java
int binarySearch(int[] a, int target) {
    int low = 0, high = a.length - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (a[mid] == target) return mid;
        if (a[mid] < target) low = mid + 1;
        else high = mid - 1;
    }
    return -1;
}
```

Use `low + (high - low) / 2` to avoid overflow in `low + high`.

## 6.3 Lower bound and upper bound

-   Lower bound: first index with value `>= target`.
-   Upper bound: first index with value `> target`.

These are useful for duplicates, insertion positions and counting
occurrences.

## 6.4 Binary search on answer

Sometimes the answer is not an array index. If you can test whether a
candidate capacity, speed or time is feasible, and feasibility changes
monotonically, binary search the answer.

General plan: 1. Define the smallest and largest possible answer. 2.
Write `can(candidate)`. 3. Prove feasibility is monotonic. 4. Find the
first or last feasible candidate.

### LeetCode practice

-   704 Binary Search
-   35 Search Insert Position
-   34 Find First and Last Position of Element in Sorted Array
-   69 Sqrt(x)
-   74 Search a 2D Matrix
-   153 Find Minimum in Rotated Sorted Array
-   33 Search in Rotated Sorted Array
-   162 Find Peak Element
-   875 Koko Eating Bananas
-   1011 Capacity To Ship Packages Within D Days
-   1482 Minimum Number of Days to Make m Bouquets
-   4 Median of Two Sorted Arrays (advanced)

------------------------------------------------------------------------

# Chapter 7. Sorting

Sorting rearranges elements into an order.

  Algorithm                    Best      Average        Worst Stable?
  ---------------- ---------------- ------------ ------------ ------------
  Bubble sort        O(n) optimized        O(n²)        O(n²) Yes
  Selection sort              O(n²)        O(n²)        O(n²) No
  Insertion sort               O(n)        O(n²)        O(n²) Yes
  Merge sort             O(n log n)   O(n log n)   O(n log n) Yes
  Quicksort              O(n log n)   O(n log n)        O(n²) Usually no
  Heap sort              O(n log n)   O(n log n)   O(n log n) No

### 7.1 Bubble sort

Repeatedly compare adjacent elements and swap if out of order. Easy to
understand, inefficient for large inputs.

### 7.2 Selection sort

Select the smallest remaining element and put it in the next position.
O(n²) comparisons.

### 7.3 Insertion sort

Maintain a sorted prefix and insert each next element into its correct
location. Good for small or nearly sorted arrays.

### 7.4 Merge sort

Divide the array into halves, recursively sort each half, then merge the
sorted halves. O(n log n) time and typically O(n) extra array space.

### 7.5 Quicksort

Choose a pivot, partition elements around it, and recursively sort
partitions. Average O(n log n), worst O(n²) with poor pivot choices.
Randomized or robust pivot selection reduces the chance of pathological
behavior.

### 7.6 Heap sort

Build a heap and repeatedly remove the maximum or minimum. O(n log n)
time.

For interviews, know the ideas, complexity, stability and when each is
useful. In ordinary Java interview solutions, `Arrays.sort` is usually
appropriate unless the question asks you to implement a sort.

### LeetCode practice

-   912 Sort an Array
-   75 Sort Colors
-   179 Largest Number
-   148 Sort List
-   324 Wiggle Sort II

------------------------------------------------------------------------

# Chapter 8. Hashing --- HashMap and HashSet

Hashing maps a key to a bucket so that lookup can be fast on average.

Use: - `HashMap<K,V>` when you need a value associated with a key. -
`HashSet<T>` when you only need to know whether something exists.

## 8.1 Frequency map

``` java
Map<Integer, Integer> freq = new HashMap<>();
for (int x : nums) {
    freq.put(x, freq.getOrDefault(x, 0) + 1);
}
```

## 8.2 Two Sum pattern

For each number `x`, look for `target - x` among previously seen
numbers. Store value to index in a map. This gives average O(n) time and
O(n) space.

## 8.3 Prefix sum + hashmap

For subarray sum equal to k, let the running prefix sum be `sum`. A
previous prefix `sum - k` means the intervening subarray totals k. Store
how often each prefix has appeared; initialize frequency of prefix zero
to one.

### LeetCode practice

-   1 Two Sum
-   36 Valid Sudoku
-   128 Longest Consecutive Sequence
-   202 Happy Number
-   205 Isomorphic Strings
-   347 Top K Frequent Elements
-   349 Intersection of Two Arrays
-   454 4Sum II
-   560 Subarray Sum Equals K
-   146 LRU Cache

------------------------------------------------------------------------

# Chapter 9. Linked Lists

A linked list stores nodes connected by references. A singly linked node
contains a value and a pointer to the next node.

``` java
class ListNode {
    int val;
    ListNode next;

    ListNode(int val) {
        this.val = val;
    }
}
```

Unlike arrays, linked-list nodes need not be contiguous in memory.
Accessing the kth element requires traversal: O(n). Inserting after a
known node is O(1).

## 9.1 Traversal

``` java
ListNode current = head;
while (current != null) {
    System.out.println(current.val);
    current = current.next;
}
```

## 9.2 Reverse a linked list

``` java
ListNode reverseList(ListNode head) {
    ListNode prev = null;
    ListNode curr = head;

    while (curr != null) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```

Three references are essential: previous, current and saved next. Time
O(n), extra space O(1).

## 9.3 Slow and fast pointers

Move slow one step and fast two steps: - If they meet, a cycle exists. -
When fast reaches the end, slow is around the middle. - Variants find
the middle, cycle entry or nth node from the end.

## 9.4 Dummy node

A dummy node before the head simplifies operations that may change the
head, such as removing nodes or merging lists.

## 9.5 Types

-   Singly linked list: next pointer.
-   Doubly linked list: previous and next pointers.
-   Circular linked list: tail connects back to the beginning.

### LeetCode practice

-   21 Merge Two Sorted Lists
-   83 Remove Duplicates from Sorted List
-   141 Linked List Cycle
-   142 Linked List Cycle II
-   19 Remove Nth Node From End of List
-   206 Reverse Linked List
-   234 Palindrome Linked List
-   876 Middle of the Linked List
-   2 Add Two Numbers
-   143 Reorder List
-   138 Copy List with Random Pointer
-   23 Merge k Sorted Lists
-   25 Reverse Nodes in k-Group

------------------------------------------------------------------------

# Chapter 10. Stacks and Queues

## 10.1 Stack --- LIFO

Last In, First Out. Think of a stack of plates.

Operations: - `push`: add to top. - `pop`: remove top. - `peek`: inspect
top.

Typical uses: matching brackets, undo operations, expression parsing,
monotonic stack, DFS.

Use `Deque<Integer> stack = new ArrayDeque<>();` in Java.

## 10.2 Queue --- FIFO

First In, First Out. Think of a line.

Operations: - `offer`: insert at back. - `poll`: remove from front. -
`peek`: inspect front.

Typical uses: BFS, task scheduling and level-order traversal.

## 10.3 Monotonic stack

A monotonic stack keeps values or indices in increasing or decreasing
order. It helps find the next greater/smaller element efficiently.

For each new value, pop elements that can no longer be the answer for
future positions; then push the current index. Each index is pushed and
popped at most once, so the total work is O(n).

## 10.4 Monotonic queue

A deque can maintain candidate maximum or minimum values for a sliding
window. Remove expired indices from the front and dominated values from
the back.

### LeetCode practice

-   20 Valid Parentheses
-   155 Min Stack
-   225 Implement Stack using Queues
-   232 Implement Queue using Stacks
-   739 Daily Temperatures
-   496 Next Greater Element I
-   503 Next Greater Element II
-   42 Trapping Rain Water
-   84 Largest Rectangle in Histogram
-   239 Sliding Window Maximum
-   394 Decode String
-   71 Simplify Path

------------------------------------------------------------------------

# Chapter 11. Trees and Binary Trees

A tree is a hierarchical structure. A binary tree node has at most two
children: left and right.

``` java
class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;

    TreeNode(int val) {
        this.val = val;
    }
}
```

Important terms: - Root: top node. - Parent/child: direct
relationship. - Leaf: node with no children. - Depth: distance from
root. - Height: longest downward path to a leaf (state your
convention). - Subtree: a node and all its descendants.

## 11.1 DFS traversals

-   Preorder: root, left, right.
-   Inorder: left, root, right.
-   Postorder: left, right, root.

``` java
void inorder(TreeNode root) {
    if (root == null) return;
    inorder(root.left);
    System.out.println(root.val);
    inorder(root.right);
}
```

A traversal visits each node once: O(n) time. Recursive stack space is
O(h), where h is tree height.

## 11.2 Level-order traversal --- BFS

Use a queue. Process the number of nodes currently in the queue to
separate levels.

``` java
List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;

    Queue<TreeNode> q = new ArrayDeque<>();
    q.offer(root);

    while (!q.isEmpty()) {
        int size = q.size();
        List<Integer> level = new ArrayList<>();

        for (int i = 0; i < size; i++) {
            TreeNode node = q.poll();
            level.add(node.val);

            if (node.left != null) q.offer(node.left);
            if (node.right != null) q.offer(node.right);
        }
        result.add(level);
    }
    return result;
}
```

## 11.3 Binary Search Tree (BST)

A BST follows an ordering rule: values in the left subtree are smaller
and values in the right subtree are larger, subject to the duplicate
policy.

Search/insert/delete are O(h). In a balanced tree h is O(log n); in a
skewed tree h can be O(n).

Inorder traversal of a BST produces sorted values.

## 11.4 Balanced trees

AVL and Red-Black trees keep height logarithmic through rotations or
balancing rules. Java's `TreeMap` and `TreeSet` use a balanced search
tree.

## 11.5 Lowest Common Ancestor

For a general binary tree, recursively search left and right. If both
sides return a node, current root is the LCA. BST LCA can exploit value
ordering.

## 11.6 Tree problem-solving questions

-   What should a recursive call return?
-   What is the base case for null?
-   Does the answer depend on left, right or both subtrees?
-   Do I need a global answer, or can the result be returned upward?
-   Is this a DFS or level-order problem?

### LeetCode practice

-   94 Binary Tree Inorder Traversal
-   104 Maximum Depth of Binary Tree
-   100 Same Tree
-   226 Invert Binary Tree
-   101 Symmetric Tree
-   102 Binary Tree Level Order Traversal
-   543 Diameter of Binary Tree
-   110 Balanced Binary Tree
-   112 Path Sum
-   98 Validate Binary Search Tree
-   230 Kth Smallest Element in a BST
-   235 Lowest Common Ancestor of a BST
-   236 Lowest Common Ancestor of a Binary Tree
-   105 Construct Binary Tree from Preorder and Inorder Traversal
-   124 Binary Tree Maximum Path Sum
-   297 Serialize and Deserialize Binary Tree

------------------------------------------------------------------------

# Chapter 12. Heaps and Priority Queues

A heap is a complete binary tree with a heap-order property: - Min-heap:
parent is no greater than children. - Max-heap: parent is no smaller
than children.

A heap supports: - Peek min/max: O(1). - Insert: O(log n). - Remove
min/max: O(log n). - Build heap: O(n).

Java's `PriorityQueue` is a min-heap by default.

``` java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.offer(8);
pq.offer(3);
pq.offer(5);
System.out.println(pq.poll()); // 3
```

### Top K pattern

To find the k largest elements, maintain a min-heap of size k. Add each
value; if size exceeds k, remove the smallest. The heap contains the k
largest seen values.

### LeetCode practice

-   215 Kth Largest Element in an Array
-   347 Top K Frequent Elements
-   703 Kth Largest Element in a Stream
-   1046 Last Stone Weight
-   973 K Closest Points to Origin
-   295 Find Median from Data Stream
-   23 Merge k Sorted Lists
-   621 Task Scheduler

------------------------------------------------------------------------

# Chapter 13. Tries

A trie is a prefix tree used for strings. Each edge represents a
character; a node can mark the end of a complete word.

Useful for: - Prefix search. - Dictionary lookup. - Autocomplete. - Word
search with shared prefixes.

For a lowercase English alphabet, each node may hold 26 child references
and an `isWord` flag.

A search or insertion takes O(L), where L is the word length, under
fixed-alphabet assumptions.

### LeetCode practice

-   208 Implement Trie (Prefix Tree)
-   211 Design Add and Search Words Data Structure
-   212 Word Search II
-   648 Replace Words

------------------------------------------------------------------------

# PART III --- PROBLEM-SOLVING TECHNIQUES

# Chapter 14. Two Pointers

Two pointers use two indices to reduce repeated work.

Common forms: 1. Opposite ends: start and end move toward each other. 2.
Same direction: slow and fast pointers. 3. Two arrays: merge or compare
sorted sequences.

Use when the input is sorted, when looking for pairs, when removing
duplicates in place, or when comparing from both ends.

Example: In a sorted array, to find whether two values sum to target: -
If sum is too small, move left forward. - If sum is too large, move
right backward. - Otherwise, a pair is found.

This is O(n) time and O(1) extra space.

### Practice

-   167 Two Sum II --- Input Array Is Sorted
-   125 Valid Palindrome
-   11 Container With Most Water
-   15 3Sum
-   26 Remove Duplicates from Sorted Array
-   283 Move Zeroes
-   42 Trapping Rain Water
-   75 Sort Colors

------------------------------------------------------------------------

# Chapter 15. Sliding Window

A sliding window is a contiguous range that expands and/or shrinks while
maintaining useful information.

## 15.1 Fixed-size window

For each window of length k, add the new right element and remove the
element leaving from the left. This can turn O(nk) recomputation into
O(n).

## 15.2 Variable-size window

Typical pattern: 1. Expand the right boundary. 2. Update counts or sum.
3. While the window violates the condition, move left and update state.
4. Update the best answer when valid.

Be careful: a simple sum-based sliding window often relies on
non-negative numbers. Negative values can break monotonic assumptions;
prefix sums or other methods may be needed.

### Practice

-   643 Maximum Average Subarray I
-   209 Minimum Size Subarray Sum
-   3 Longest Substring Without Repeating Characters
-   424 Longest Repeating Character Replacement
-   567 Permutation in String
-   438 Find All Anagrams in a String
-   1004 Max Consecutive Ones III
-   76 Minimum Window Substring
-   239 Sliding Window Maximum

------------------------------------------------------------------------

# Chapter 16. Prefix Sums and Subarray Patterns

A subarray is contiguous. A subsequence is not necessarily contiguous.

For prefix sums `P`, sum of `[l, r]` is `P[r] - P[l-1]`.

For count of subarrays with sum k: - Keep running sum `s`. - The number
of earlier prefixes equal to `s-k` gives the number of subarrays ending
here with sum k. - Add current prefix to the map after counting.

Initialize map with `{0: 1}` so subarrays starting at index zero are
counted.

### Practice

-   303 Range Sum Query --- Immutable
-   525 Contiguous Array
-   560 Subarray Sum Equals K
-   724 Find Pivot Index
-   974 Subarray Sums Divisible by K
-   238 Product of Array Except Self
-   1109 Corporate Flight Bookings

------------------------------------------------------------------------

# Chapter 17. Recursion

Recursion is when a function solves a problem by calling itself on
smaller instances.

Every correct recursive solution needs: 1. A base case. 2. Progress
toward the base case. 3. A clear relationship between the current answer
and smaller answers.

Example factorial:

``` java
long factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}
```

The recursion depth is O(n), so stack space is O(n).

Before coding recursion, write down: - Meaning of the function. - Base
case. - What each recursive call represents. - How results are combined.

Avoid recursion when depth may be huge and an iterative solution is
safer.

### Practice

-   509 Fibonacci Number
-   206 Reverse Linked List
-   21 Merge Two Sorted Lists
-   104 Maximum Depth of Binary Tree
-   50 Pow(x, n)
-   779 K-th Symbol in Grammar

------------------------------------------------------------------------

# Chapter 18. Backtracking

Backtracking explores choices, then undoes a choice to explore another
path.

General structure:

``` java
void backtrack(State state) {
    if (isComplete(state)) {
        saveAnswer(state);
        return;
    }

    for (Choice choice : availableChoices(state)) {
        make(choice);
        backtrack(updatedState);
        undo(choice);
    }
}
```

The key is to define: - State: what describes the current partial
solution? - Choices: what can be selected next? - Constraint: what makes
a partial solution invalid? - Goal: when is a complete answer reached? -
Undo: how is the state restored?

Backtracking often has exponential time because it explores many
possibilities. Pruning cuts off branches that cannot lead to a valid
answer.

### Classic patterns

-   Subsets: choose or skip each item.
-   Permutations: choose an unused item at each depth.
-   Combination sum: choose candidates while respecting target and reuse
    rules.
-   Grid search: mark a cell, explore neighbors, then unmark.
-   Constraint search: validate partial assignments early.

### Practice

-   78 Subsets
-   90 Subsets II
-   46 Permutations
-   47 Permutations II
-   39 Combination Sum
-   40 Combination Sum II
-   17 Letter Combinations of a Phone Number
-   22 Generate Parentheses
-   79 Word Search
-   51 N-Queens
-   37 Sudoku Solver

------------------------------------------------------------------------

# Chapter 19. Greedy Algorithms

A greedy algorithm makes the best-looking local choice at each step. It
works only when those choices can be proven to lead to a global optimum.

Do not assume a greedy idea is correct because it seems intuitive. Look
for an exchange argument, a stays-ahead proof, or a structural theorem.

Typical examples: - Select compatible intervals by earliest finishing
time. - Choose the smallest available task cost in certain scheduling
problems. - Build optimal prefix codes using Huffman coding.

### Practice

-   55 Jump Game
-   45 Jump Game II
-   121 Best Time to Buy and Sell Stock
-   134 Gas Station
-   435 Non-overlapping Intervals
-   452 Minimum Number of Arrows to Burst Balloons
-   455 Assign Cookies
-   763 Partition Labels
-   621 Task Scheduler
-   135 Candy

------------------------------------------------------------------------

# Chapter 20. Dynamic Programming (DP)

Dynamic programming solves problems with overlapping subproblems and
optimal substructure by storing results rather than recomputing them.

## 20.1 How to recognize DP

Ask: - Are there repeated subproblems? - Can the answer be built from
smaller states? - Does the problem ask for count, minimum, maximum,
feasibility or number of ways? - Can I define a state that captures all
information needed for the future?

## 20.2 Five steps for a DP solution

1.  **State:** Define what `dp[i]` or `dp[i][j]` means.
2.  **Transition:** Write how a state depends on previous states.
3.  **Base cases:** Set the smallest valid states.
4.  **Order:** Compute dependencies before the current state.
5.  **Answer:** Identify the required state or aggregate.

Then analyze time and space.

## 20.3 Memoization vs tabulation

-   Memoization: top-down recursion plus cache.
-   Tabulation: bottom-up iteration.

Both can represent the same recurrence. Tabulation often avoids
recursion-stack overhead.

## 20.4 One-dimensional DP

Fibonacci: `dp[i] = dp[i-1] + dp[i-2]`.

Climbing stairs: `dp[i] = dp[i-1] + dp[i-2]`, with base cases matching
the problem's definition.

House Robber: `dp[i] = max(dp[i-1], nums[i] + dp[i-2])`. At each house,
either skip it or take it and skip its neighbor.

## 20.5 Grid DP

For paths moving only right/down: `dp[r][c] = dp[r-1][c] + dp[r][c-1]`,
adjusted for boundaries and blocked cells.

## 20.6 Knapsack

For 0/1 knapsack, each item can be used at most once. A one-dimensional
capacity DP is commonly updated from high capacity to low capacity so
the same item is not reused in the same iteration.

For unbounded knapsack, items can be reused; update order differs.

## 20.7 Subsequence DP

Longest Increasing Subsequence: - O(n²) DP: `dp[i]` is the LIS ending at
i. - O(n log n) method: maintain the smallest possible tail for each
subsequence length.

Longest Common Subsequence: `dp[i][j]` describes the LCS length for
prefixes of two strings. If characters match, extend the diagonal;
otherwise take the best of dropping one character from either side.

## 20.8 Interval DP

Define a state for an interval `[l, r]` and consider a final split or
choice. These problems often require O(n³) time and O(n²) space.

## 20.9 DP practice ladder

**Start** - 70 Climbing Stairs - 746 Min Cost Climbing Stairs - 509
Fibonacci Number - 1137 N-th Tribonacci Number

**Core** - 198 House Robber - 213 House Robber II - 62 Unique Paths - 63
Unique Paths II - 64 Minimum Path Sum - 322 Coin Change - 518 Coin
Change II - 300 Longest Increasing Subsequence - 1143 Longest Common
Subsequence - 139 Word Break - 416 Partition Equal Subset Sum

**Advanced** - 72 Edit Distance - 115 Distinct Subsequences - 312 Burst
Balloons - 10 Regular Expression Matching - 97 Interleaving String - 123
Best Time to Buy and Sell Stock III

------------------------------------------------------------------------

# PART IV --- GRAPHS AND ADVANCED STRUCTURES

# Chapter 21. Graphs

A graph contains vertices (nodes) and edges (connections).

Types: - Directed / undirected. - Weighted / unweighted. - Cyclic /
acyclic. - Connected / disconnected.

## 21.1 Representations

**Adjacency list** is usually preferred for sparse graphs.

``` java
int n = 5;
List<List<Integer>> graph = new ArrayList<>();

for (int i = 0; i < n; i++) {
    graph.add(new ArrayList<>());
}

// Undirected edge u-v
graph.get(u).add(v);
graph.get(v).add(u);
```

Adjacency matrix uses O(V²) space and gives O(1) edge lookup. An
adjacency list uses O(V+E) space.

## 21.2 BFS

Breadth-first search explores level by level using a queue. In an
unweighted graph, BFS finds shortest paths in number of edges.

Mark nodes visited when enqueuing them, not only when removing them, to
avoid duplicate queue entries.

Time O(V+E) with adjacency lists.

## 21.3 DFS

Depth-first search explores as far as possible before backtracking. Use
recursion or an explicit stack. It is useful for connected components,
cycle detection, path exploration and topological algorithms.

Time O(V+E).

## 21.4 Cycle detection

-   Undirected graph: DFS with parent tracking, or DSU.
-   Directed graph: DFS colors (unvisited, visiting, completed) or
    topological sorting.
-   Be careful to distinguish an edge to the parent from a genuine back
    edge in an undirected graph.

## 21.5 Topological sorting

A topological ordering exists only for a directed acyclic graph (DAG).
Kahn's algorithm: 1. Compute indegrees. 2. Add all zero-indegree nodes
to a queue. 3. Remove one, append to answer, and reduce its neighbors'
indegrees. 4. If fewer than V nodes are processed, a cycle exists.

## 21.6 Shortest paths

-   BFS: unweighted graphs.
-   Dijkstra: non-negative edge weights.
-   Bellman-Ford: handles negative edges and detects reachable negative
    cycles.
-   Floyd-Warshall: all-pairs shortest paths, O(V³).
-   DAG shortest paths: process vertices in topological order.

Dijkstra is not correct with negative edge weights.

## 21.7 Minimum spanning tree

A minimum spanning tree connects all vertices of a connected,
undirected, weighted graph with minimum total edge weight and no cycles.

-   Kruskal: sort edges, add an edge if it joins different components;
    uses DSU.
-   Prim: grow the tree by repeatedly selecting the cheapest edge
    leaving the current tree.

## 21.8 Disjoint Set Union (Union-Find)

DSU maintains disjoint components: - `find(x)`: identify component
representative. - `union(a,b)`: merge components.

Use path compression and union by size/rank for near-constant amortized
operations.

### Graph LeetCode practice

-   1971 Find if Path Exists in Graph
-   200 Number of Islands
-   133 Clone Graph
-   695 Max Area of Island
-   994 Rotting Oranges
-   417 Pacific Atlantic Water Flow
-   207 Course Schedule
-   210 Course Schedule II
-   684 Redundant Connection
-   721 Accounts Merge
-   743 Network Delay Time
-   787 Cheapest Flights Within K Stops
-   1584 Min Cost to Connect All Points
-   127 Word Ladder
-   1091 Shortest Path in Binary Matrix

------------------------------------------------------------------------

# Chapter 22. Disjoint Set Union in Detail

Maintain an array `parent` and `size`.

``` java
class DSU {
    int[] parent;
    int[] size;

    DSU(int n) {
        parent = new int[n];
        size = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;
            size[i] = 1;
        }
    }

    int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }
        return parent[x];
    }

    boolean union(int a, int b) {
        int ra = find(a);
        int rb = find(b);

        if (ra == rb) return false;

        if (size[ra] < size[rb]) {
            int temp = ra;
            ra = rb;
            rb = temp;
        }

        parent[rb] = ra;
        size[ra] += size[rb];
        return true;
    }
}
```

With path compression and union by size, operations are amortized
O(α(n)), where α is the inverse Ackermann function and grows extremely
slowly.

Practice: 547 Number of Provinces, 684 Redundant Connection, 721
Accounts Merge, 990 Satisfiability of Equality Equations.

------------------------------------------------------------------------

# Chapter 23. Bit Manipulation

Integers are represented in binary. Bit operations work directly on
their binary representation.

Operators: - `&` AND - `|` OR - `^` XOR - `~` NOT - `<<` left shift -
`>>` signed right shift - `>>>` unsigned right shift

Useful identities: - `x & 1` checks the least significant bit. -
`x & (x - 1)` clears the lowest set bit. - `x & -x` isolates the lowest
set bit for two's-complement integers. - `x ^ x = 0`. - `x ^ 0 = x`.

Check whether a positive integer is a power of two:

``` java
boolean isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}
```

Be aware of signed integers, overflow and Java's shift rules. For 64-bit
values use `long`.

### Practice

-   136 Single Number
-   191 Number of 1 Bits
-   190 Reverse Bits
-   338 Counting Bits
-   268 Missing Number
-   371 Sum of Two Integers
-   78 Subsets (bitmask approach)
-   201 Bitwise AND of Numbers Range

------------------------------------------------------------------------

# Chapter 24. Advanced Topics to Know

These topics are useful for stronger interviews, competitive programming
and specialist roles. Learn them after the core material.

## 24.1 Segment tree

Supports range queries and updates, often in O(log n). Common queries:
sum, minimum, maximum. Lazy propagation supports certain range updates
efficiently.

## 24.2 Fenwick tree (Binary Indexed Tree)

Supports prefix sums and point updates in O(log n), using O(n) space.
Often simpler than a segment tree for cumulative-frequency problems.

## 24.3 Sparse table

Preprocesses a static array for range queries such as minimum. Build O(n
log n), query O(1) for idempotent operations such as min/max; it does
not support arbitrary updates efficiently.

## 24.4 KMP string matching

Uses a longest-prefix-suffix (LPS) array to avoid rechecking characters.
Pattern matching takes O(n+m) time.

## 24.5 Rabin-Karp

Uses rolling hashes to compare substrings efficiently. Hash collisions
are possible, so verify matches when correctness requires it.

## 24.6 Aho-Corasick

Matches multiple patterns using a trie plus failure links.

## 24.7 Geometry and sweep line

Sort events or endpoints and process them in order. Useful for interval
overlap, skyline and computational geometry problems.

### Advanced practice

-   307 Range Sum Query --- Mutable
-   315 Count of Smaller Numbers After Self
-   327 Count of Range Sum
-   218 The Skyline Problem
-   28 Find the Index of the First Occurrence in a String
-   214 Shortest Palindrome

------------------------------------------------------------------------

# PART V --- INTERVIEW PROBLEM-SOLVING

# Chapter 25. How to Solve an Unseen Coding Problem

Use this repeatable process in interviews and on LeetCode.

## Step 1: Clarify

Ask or identify: - What are the input constraints? - Can the input be
empty? - Are values negative? - Are duplicates allowed? - Is the array
sorted? - Can I modify the input? - What should happen when no answer
exists?

## Step 2: Work through examples

Use: - A normal example. - A smallest possible example. - An edge
case. - A case that breaks your first idea.

## Step 3: State a brute-force approach

A brute-force solution helps establish correctness. Explain its
complexity and why it may be too slow.

## Step 4: Find the pattern

Ask: - Sorted input? Binary search or two pointers. - Contiguous range?
Sliding window or prefix sum. - Frequency or membership? Hash map/set. -
Next greater/smaller? Monotonic stack. - Hierarchical structure? Tree
DFS/BFS. - Unweighted shortest path? BFS. - Repeated optimal
subproblems? DP. - Explore all valid combinations? Backtracking. -
Repeated minimum/maximum selection? Heap.

## Step 5: Prove the approach

Explain why every element or state is handled correctly. A useful
invariant is a statement that remains true after every iteration.

## Step 6: Code carefully

Use meaningful names, avoid unnecessary complexity and handle null/empty
cases.

## Step 7: Test

Trace: - Smallest input. - Duplicates. - Negative values. - Already
sorted and reverse sorted. - All equal values. - No solution. - Large
values / overflow. - Boundary indices.

## Step 8: Analyze

State time and auxiliary space complexity. Mention trade-offs.

------------------------------------------------------------------------

# Chapter 26. Common Interview Patterns --- Recognition Guide

  Clue in the question                                First pattern to consider
  --------------------------------------------------- -------------------------------------
  Sorted array, pair or target                        Two pointers / binary search
  Longest or shortest contiguous segment              Sliding window
  Number of subarrays with target sum                 Prefix sum + hashmap
  Frequency, duplicate or membership                  HashMap / HashSet
  Next greater or smaller element                     Monotonic stack
  Top K / repeatedly get smallest                     Heap
  Level-by-level traversal                            BFS
  Connected regions                                   DFS / BFS / DSU
  Dependency ordering                                 Topological sort
  Unweighted shortest path                            BFS
  Non-negative weighted shortest path                 Dijkstra
  All combinations or arrangements                    Backtracking
  Minimum cost / maximum value with repeated states   DP
  Range query and updates                             Prefix sum / Fenwick / segment tree
  Prefix dictionary search                            Trie

These are starting hypotheses, not guarantees. Always verify the
constraints and correctness.

------------------------------------------------------------------------

# Chapter 27. Complexity Cheat Sheet

  Structure / algorithm       Typical operation               Complexity
  --------------------------- ------------------------- ----------------
  Array                       Index access                          O(1)
  Array                       Search unsorted                       O(n)
  ArrayList                   Append (amortized)                    O(1)
  ArrayList                   Insert/delete middle                  O(n)
  Linked list                 Search                                O(n)
  Linked list                 Insert after known node               O(1)
  HashMap / HashSet           Lookup average                        O(1)
  TreeMap / TreeSet           Search/insert/delete              O(log n)
  Stack / Queue               Push/pop or offer/poll                O(1)
  Binary heap                 Peek                                  O(1)
  Binary heap                 Insert/remove top                 O(log n)
  Binary search               Search sorted array               O(log n)
  Merge sort                  Sort                            O(n log n)
  BFS / DFS                   Traverse adjacency list             O(V+E)
  Dijkstra with binary heap   Shortest paths              O((V+E) log V)
  DSU                         Find/union amortized               O(α(n))

Complexity depends on representation and assumptions. For example,
hash-table operations are average-case, not a universal worst-case
guarantee.

------------------------------------------------------------------------

# PART VI --- PLACEMENT ROADMAP

# Chapter 28. A 24-Week DSA Roadmap

This plan assumes you are learning Java DSA from fundamentals while
continuing your B.Tech coursework and other technical interests. Adjust
the pace if a topic needs more practice.

  -----------------------------------------------------------------------
  Weeks                   Focus                   Expected outcome
  ----------------------- ----------------------- -----------------------
  1--2                    Java essentials,        Write basic solutions
                          complexity, arrays      independently

  3                       Strings and hashing     Frequency maps and
                                                  string patterns

  4                       Searching and sorting   Binary search and
                                                  sorting knowledge

  5                       Two pointers and        Recognize
                          sliding window          contiguous/pair
                                                  patterns

  6                       Prefix sums and         Solve range and
                          subarrays               subarray questions

  7--8                    Linked lists, stacks,   Pointer and
                          queues                  monotonic-stack
                                                  problems

  9--10                   Recursion and           Generate
                          backtracking            subsets/permutations

  11--12                  Trees and BST           DFS, BFS and recursion
                                                  confidence

  13                      Heaps and tries         Top K and prefix
                                                  problems

  14--16                  Graphs, BFS, DFS, DSU   Components, cycles,
                                                  shortest paths

  17--19                  Dynamic programming     1D, grid, knapsack and
                                                  subsequence DP

  20                      Greedy and bit          Prove choices and use
                          manipulation            bit patterns

  21--22                  Mixed medium problems   Pattern recognition
                                                  without topic hints

  23                      Advanced topics and     Fill gaps; learn
                          revision                selected advanced
                                                  structures

  24                      Mock interviews and     Explain, code and test
                          timed practice          under pressure
  -----------------------------------------------------------------------

## Weekly targets

A sustainable target is 8--12 carefully attempted problems per week at
first. Increase only when you can explain and reproduce solutions. A
smaller number solved deeply is better than dozens copied.

For each problem: - Attempt independently for 20--35 minutes, depending
on difficulty. - If stuck, take a small hint rather than immediately
reading the full solution. - After learning the solution, close it and
implement again. - Record the key observation. - Re-solve later without
looking.

## Your DSA progress tracker

  Milestone                                   Target
  ------------------------------------- ------------
  Easy problems understood and solved             50
  Core medium problems solved                    100
  Advanced / stretch problems                     30
  Total meaningful practice target               180
  Mock interviews                             10--15
  Revision cycles for weak problems       At least 2

These are planning targets, not company cutoffs. Quality, consistency
and explanation matter more than a raw problem count.

------------------------------------------------------------------------

# Chapter 29. A Core LeetCode Curriculum

Use this as a structured checklist. Problem numbers are LeetCode IDs;
search by ID or exact title. Difficulty labels and platform content can
change, so use the problem statement's constraints as the authority.

## Foundation

-   [ ] 1480 Running Sum of 1d Array
-   [ ] 1920 Build Array from Permutation
-   [ ] 1672 Richest Customer Wealth
-   [ ] 217 Contains Duplicate
-   [ ] 242 Valid Anagram
-   [ ] 1 Two Sum
-   [ ] 121 Best Time to Buy and Sell Stock
-   [ ] 704 Binary Search
-   [ ] 35 Search Insert Position
-   [ ] 26 Remove Duplicates from Sorted Array

## Arrays and strings

-   [ ] 283 Move Zeroes
-   [ ] 169 Majority Element
-   [ ] 53 Maximum Subarray
-   [ ] 238 Product of Array Except Self
-   [ ] 15 3Sum
-   [ ] 56 Merge Intervals
-   [ ] 49 Group Anagrams
-   [ ] 125 Valid Palindrome
-   [ ] 3 Longest Substring Without Repeating Characters
-   [ ] 5 Longest Palindromic Substring
-   [ ] 76 Minimum Window Substring

## Linked lists and linear structures

-   [ ] 206 Reverse Linked List
-   [ ] 21 Merge Two Sorted Lists
-   [ ] 141 Linked List Cycle
-   [ ] 19 Remove Nth Node From End of List
-   [ ] 143 Reorder List
-   [ ] 20 Valid Parentheses
-   [ ] 155 Min Stack
-   [ ] 739 Daily Temperatures
-   [ ] 84 Largest Rectangle in Histogram
-   [ ] 239 Sliding Window Maximum

## Trees and heaps

-   [ ] 104 Maximum Depth of Binary Tree
-   [ ] 226 Invert Binary Tree
-   [ ] 102 Binary Tree Level Order Traversal
-   [ ] 98 Validate Binary Search Tree
-   [ ] 230 Kth Smallest Element in a BST
-   [ ] 236 Lowest Common Ancestor of a Binary Tree
-   [ ] 543 Diameter of Binary Tree
-   [ ] 215 Kth Largest Element in an Array
-   [ ] 347 Top K Frequent Elements
-   [ ] 295 Find Median from Data Stream

## Backtracking and greedy

-   [ ] 78 Subsets
-   [ ] 46 Permutations
-   [ ] 39 Combination Sum
-   [ ] 22 Generate Parentheses
-   [ ] 79 Word Search
-   [ ] 55 Jump Game
-   [ ] 45 Jump Game II
-   [ ] 435 Non-overlapping Intervals
-   [ ] 763 Partition Labels

## Graphs

-   [ ] 200 Number of Islands
-   [ ] 133 Clone Graph
-   [ ] 994 Rotting Oranges
-   [ ] 207 Course Schedule
-   [ ] 210 Course Schedule II
-   [ ] 684 Redundant Connection
-   [ ] 547 Number of Provinces
-   [ ] 743 Network Delay Time
-   [ ] 1584 Min Cost to Connect All Points
-   [ ] 127 Word Ladder

## Dynamic programming

-   [ ] 70 Climbing Stairs
-   [ ] 198 House Robber
-   [ ] 213 House Robber II
-   [ ] 322 Coin Change
-   [ ] 518 Coin Change II
-   [ ] 300 Longest Increasing Subsequence
-   [ ] 1143 Longest Common Subsequence
-   [ ] 139 Word Break
-   [ ] 416 Partition Equal Subset Sum
-   [ ] 72 Edit Distance

## Advanced / stretch

-   [ ] 4 Median of Two Sorted Arrays
-   [ ] 23 Merge k Sorted Lists
-   [ ] 124 Binary Tree Maximum Path Sum
-   [ ] 297 Serialize and Deserialize Binary Tree
-   [ ] 312 Burst Balloons
-   [ ] 315 Count of Smaller Numbers After Self
-   [ ] 327 Count of Range Sum

------------------------------------------------------------------------

# PART VII --- COMPUTER SCIENCE FUNDAMENTALS FOR SDE ROLES

DSA is essential, but it is not the whole interview. For product-company
SDE roles, prepare these alongside DSA.

## Chapter 30. Object-Oriented Programming

Know the four common principles: - Encapsulation: keep data and
operations together; control access. - Abstraction: expose essential
behavior while hiding implementation details. - Inheritance: derive a
class from another class. - Polymorphism: one interface or parent type
can represent different implementations.

Also understand: - Class vs object. - Constructor. - Method overloading
vs overriding. - Interface vs abstract class. - Access modifiers. -
`static`, `final`, `this`, `super`. - Composition vs inheritance. -
Basic SOLID principles.

## Chapter 31. Operating Systems

Understand: - Process vs thread. - Context switching. - CPU
scheduling. - Concurrency vs parallelism. - Race condition and critical
section. - Mutex, semaphore and deadlock. - Virtual memory, paging and
page faults. - Stack vs heap memory. - User mode vs kernel mode.

## Chapter 32. Database and SQL

Know: - Tables, rows, columns, primary and foreign keys. - Joins: INNER,
LEFT, RIGHT and FULL. - `GROUP BY`, `HAVING`, `ORDER BY`. - Subqueries
and common table expressions. - Indexes and their trade-offs. -
Normalization and transactions. - ACID properties. - Isolation levels
and common anomalies.

Practice SQL: - LeetCode 175 Combine Two Tables - 176 Second Highest
Salary - 177 Nth Highest Salary - 178 Rank Scores - 180 Consecutive
Numbers - 184 Department Highest Salary - 185 Department Top Three
Salaries

## Chapter 33. Computer Networks

Know: - OSI and TCP/IP models. - IP address, port, DNS. - TCP vs UDP. -
HTTP vs HTTPS. - Request/response lifecycle. - Cookies, sessions and
tokens. - REST APIs. - TLS basics. - Common status codes. - Latency,
throughput and bandwidth.

## Chapter 34. Software Engineering and Git

Prepare: - Git commit, branch, merge, rebase and pull request. - Unit,
integration and end-to-end tests. - Debugging and logging. - Clean code
and code review. - API design basics. - Basic design patterns. - Build,
deployment and CI/CD fundamentals.

For your Full-Stack direction, connect these concepts to your projects:
explain architecture, database schema, authentication, API contracts,
error handling, testing and deployment decisions.

------------------------------------------------------------------------

# PART VIII --- INTERVIEW READINESS

# Chapter 35. How to Explain a Solution

A strong interview explanation follows this order:

1.  Restate the problem.
2.  Clarify constraints.
3.  Explain the brute-force approach.
4.  Identify why it is too slow or uses too much space.
5.  Introduce the optimized pattern.
6.  Explain correctness with an invariant or short proof.
7.  Write code while communicating.
8.  Dry-run an example.
9.  State time and space complexity.
10. Discuss edge cases and alternatives.

Do not silently code for 25 minutes. Interviewers are evaluating
reasoning and communication as well as the final code.

## Common mistakes to avoid

-   Starting to code before understanding the input.
-   Ignoring constraints.
-   Using `int` when sums can overflow.
-   Confusing substring and subsequence.
-   Forgetting empty input or null roots.
-   Off-by-one errors in binary search.
-   Modifying a list while iterating incorrectly.
-   Using recursion without considering stack depth.
-   Claiming O(1) for every hash-table operation.
-   Memorizing code without understanding its invariant.
-   Giving complexity without accounting for auxiliary memory.

## Behavioral preparation

Prepare concise STAR stories: - Situation: context. - Task: your
responsibility. - Action: what you personally did. - Result: measurable
or observable outcome.

Prepare to discuss: - A project you built end-to-end. - A difficult bug
you solved. - A technical trade-off you made. - A time you learned a new
tool. - A team disagreement or collaboration. - A failure and what
changed afterward.

------------------------------------------------------------------------

# PART IX --- REVISION AND PERSONAL STUDY SYSTEM

# Chapter 36. The DSA Mistake Notebook

For every problem you cannot solve, record:

``` text
Problem:
Topic:
Difficulty:
My first approach:
Why it failed:
Key observation:
Correct pattern:
Time complexity:
Space complexity:
Edge case I missed:
Can I solve it without help? Yes / No
Next revision date:
```

Classify mistakes: - Concept gap. - Pattern not recognized. - Wrong data
structure. - Incorrect invariant. - Boundary error. - Java syntax/API
issue. - Complexity too high. - Failed edge case.

Review mistakes weekly. Re-solving a problem from memory is more
valuable than rereading its solution.

# Chapter 37. Daily Study Template

**Two-hour weekday session**

  Time     Activity
  -------- ----------------------------
  10 min   Recall yesterday's concept
  25 min   Learn one idea
  55 min   Solve one or two problems
  20 min   Review, test and analyze
  10 min   Update mistake notebook

**Three-hour weekend session**

-   45 minutes: revise a weak topic.
-   75 minutes: solve a medium problem independently.
-   30 minutes: timed mixed questions.
-   30 minutes: review and explain one solution aloud.

Do not force a new topic every day. If you cannot solve basic questions
in a topic, stay there and build fluency.

# Chapter 38. Final Placement Checklist

## Programming

-   [ ] Write Java methods without syntax help.
-   [ ] Use arrays, strings and collections confidently.
-   [ ] Understand references, objects and recursion.
-   [ ] Handle overflow and edge cases.

## DSA

-   [ ] Analyze time and space complexity.
-   [ ] Solve basic array and string problems.
-   [ ] Use hashing, two pointers and sliding windows.
-   [ ] Implement binary search correctly.
-   [ ] Reverse and manipulate linked lists.
-   [ ] Use stacks, queues and heaps.
-   [ ] Traverse trees recursively and iteratively.
-   [ ] Solve graph BFS/DFS and topological-sort problems.
-   [ ] Explain Dijkstra and DSU.
-   [ ] Recognize common DP states and transitions.
-   [ ] Use backtracking and greedy reasoning.

## Interview skills

-   [ ] Explain brute force before optimization.
-   [ ] Prove why the approach works.
-   [ ] Write readable code.
-   [ ] Test edge cases.
-   [ ] State complexity accurately.
-   [ ] Solve unseen medium problems under time pressure.

## Broader SDE preparation

-   [ ] OOP and Java fundamentals.
-   [ ] DBMS and SQL.
-   [ ] Operating systems.
-   [ ] Computer networks.
-   [ ] Git, testing and debugging.
-   [ ] Projects and behavioral stories.
-   [ ] Basic system design as experience grows.

------------------------------------------------------------------------

# APPENDIX A --- Java Templates to Memorize by Understanding

## Binary search

``` java
int search(int[] a, int target) {
    int l = 0, r = a.length - 1;
    while (l <= r) {
        int m = l + (r - l) / 2;
        if (a[m] == target) return m;
        if (a[m] < target) l = m + 1;
        else r = m - 1;
    }
    return -1;
}
```

## Frequency map

``` java
Map<Integer, Integer> map = new HashMap<>();
for (int x : nums) {
    map.put(x, map.getOrDefault(x, 0) + 1);
}
```

## BFS

``` java
Queue<Integer> q = new ArrayDeque<>();
boolean[] visited = new boolean[n];

q.offer(start);
visited[start] = true;

while (!q.isEmpty()) {
    int node = q.poll();

    for (int next : graph.get(node)) {
        if (!visited[next]) {
            visited[next] = true;
            q.offer(next);
        }
    }
}
```

## DFS

``` java
void dfs(int node, List<List<Integer>> graph,
         boolean[] visited) {
    visited[node] = true;

    for (int next : graph.get(node)) {
        if (!visited[next]) {
            dfs(next, graph, visited);
        }
    }
}
```

## Tree DFS

``` java
void dfs(TreeNode root) {
    if (root == null) return;
    dfs(root.left);
    dfs(root.right);
}
```

## Backtracking

``` java
void backtrack(List<Integer> path, int[] nums,
               boolean[] used) {
    if (path.size() == nums.length) {
        // Save a copy: new ArrayList<>(path)
        return;
    }

    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;

        used[i] = true;
        path.add(nums[i]);

        backtrack(path, nums, used);

        path.remove(path.size() - 1);
        used[i] = false;
    }
}
```

## Dijkstra outline

``` java
// For non-negative edge weights.
// Store {distance, node} pairs in a min-priority queue.
// Initialize dist[start] = 0 and all others to INF.
// Pop the smallest distance.
// Skip stale queue entries.
// Relax each outgoing edge.
// Use long distances if path sums may exceed int.
```

------------------------------------------------------------------------

# APPENDIX B --- Recommended Learning Resources

Use official or well-maintained references to deepen topics and verify
Java behavior:

-   Java documentation: https://docs.oracle.com/en/java/
-   Java Collections Framework:
    https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/package-summary.html
-   LeetCode problem set: https://leetcode.com/problemset/
-   LeetCode Explore: https://leetcode.com/explore/
-   VisuAlgo (algorithm visualizations): https://visualgo.net/en
-   CP-Algorithms (advanced reference): https://cp-algorithms.com/

Use one primary learning source at a time. Constantly switching courses
wastes time.

------------------------------------------------------------------------

# A FINAL NOTE TO YOU

You do not need to become a competitive-programming expert overnight.
You need to become a reliable problem solver.

Start with arrays, strings, hashing and complexity. Do not skip
fundamentals to reach DP or graphs quickly. When you solve a problem,
ask yourself why the solution works and whether you could derive it
again tomorrow.

Your B.Tech degree gives you the foundation. Your projects demonstrate
that you can build software. DSA, CS fundamentals and communication help
you demonstrate that you can solve engineering problems.

**The target is not to finish this book. The target is to become the
engineer who can use what is in it.**

Keep showing up. One concept, one honest attempt and one improvement at
a time.
