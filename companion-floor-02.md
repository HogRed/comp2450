---
title: The Sorting Crucible — Field Notes
permalink: /companion/floor-02/
---

# Field Notes · The Sorting Crucible

*Read with ODS §11.1 (intro), §11.1.1 and §11.1.2. These notes cover what the book leaves out.*

The book gives you merge sort and quicksort cleanly, with their running times. Three things
it leaves out matter this week: its printed merge breaks ties the wrong way for you, its
quicksort picks its pivot differently from yours, and its comparisons speak a different
language from `std::sort`'s. These notes cover those gaps. They never show the finished
functions. Those are yours to write in `hero/Sort.cpp`.

---

## 1. Merge sort and stability

A sort is **stable** if items that compare equal leave in the same order they arrived. Your
starter makes it concrete:

<!-- starter: project/floor-02-starter/hero/Sort.cpp -->
```cpp
    //   - Merge sort is STABLE. That means: when two items compare equal
    //     (same weight, say), the one that started earlier stays earlier.
    //     The starter inventory has Iron key and Loaf of bread both at
    //     weight 0.1, Iron key first. After `sort inventory by weight`,
    //     which must come first? *Which line in your merge code is the
    //     one that enforces that?* (Hint: the tie-breaking comparison.)
```

Here is the merge ODS §11.1.1 prints:

<!-- ods: ch11 -->
```cpp
void merge(array<T> &a0, array<T> &a1, array<T> &a) {
  int i0 = 0, i1 = 0;
  for (int i = 0; i < a.length; i++) {
    if (i0 == a0.length)
      a[i] = a1[i1++];
    else if (i1 == a1.length)
      a[i] = a0[i0++];
    else if (compare(a0[i0], a1[i1]) < 0)
      a[i] = a0[i0++];
    else
      a[i] = a1[i1++];
  }
}
```

`a0` is the left half and `a1` the right. Look at what happens on a tie. When the two front
elements are equal, `compare` returns 0, the test `< 0` is false, and the `else` takes from
`a1`, the **right** half. Everything in the right half started *after* everything in the
left half, so a tie lets a later item jump ahead of an earlier one. As printed, this merge
is **not stable**.

That's a property of this one line, not of merge sort. Here are the same two sorted halves
merged both ways, with ties going left and then right:

<!-- output: floor-02/stability.out -->
```text
Both halves are sorted by level. Left came first in the original list.
left half:  (Ash,2) (Bryn,3) (Cole,5)
right half: (Dax,3) (Eve,5) (Fen,7)

ties take LEFT:  (Ash,2) (Bryn,3) (Dax,3) (Cole,5) (Eve,5) (Fen,7)
ties take RIGHT: (Ash,2) (Dax,3) (Bryn,3) (Eve,5) (Cole,5) (Fen,7)
```

Both results are sorted by level. Only the first one keeps Bryn ahead of Dax and Cole ahead
of Eve. So the correct statement is: **merge sort is stable when ties take from the left.**
Your starter says exactly that:

<!-- starter: project/floor-02-starter/hero/Sort.cpp -->
```cpp
    // In merge(): copy both halves into a scratch buffer, then walk both
    // halves taking the smaller front element. On a tie take from the
    // LEFT half — that one line is what keeps the sort stable.
```

Be careful translating the book line by line. Your comparator answers only "does `a` come
before `b`?" (section 3), so it can't hand you a 0 for a tie. Before you write that one
line, ask which half your `else` takes from when the front elements are equal.

The rest of ODS §11.1.1 carries over unchanged: about log₂ n levels of halving, `O(n)`
merging work per level, `O(n log n)` in every case. The scratch buffer is what makes merge
sort cost `O(n)` extra memory.

---

## 2. The pivot question

Quicksort's speed depends on how evenly each pivot splits its range. ODS §11.1.2 picks a
**random** pivot and does a **three-way** partition: less than, equal to, and greater than
the pivot. Random choice makes a bad split unlikely on *any* input. Your floor makes a
different, deterministic choice:

<!-- starter: project/floor-02-starter/hero/Sort.h -->
```cpp
//   Use the MIDDLE element as the pivot. (A first- or last-element
//   pivot hits O(n^2) on already-sorted data — you will meet the
//   Pivot Wraith.)
```

Why does a first-element pivot fail on sorted input? On sorted data the first element is
the smallest one in the range, so nothing is smaller. The split is 0 on the left and
everything else on the right, and the next range is only one shorter. This trace follows
the split sizes on the sorted values 0 to 7, counting one comparison per non-pivot element
in each range:

<!-- output: floor-02/pivot.out -->
```text
sorted input 0..7, FIRST-element pivot
  range of 8: pivot 0 -> left 0, right 7
    range of 7: pivot 1 -> left 0, right 6
      range of 6: pivot 2 -> left 0, right 5
        range of 5: pivot 3 -> left 0, right 4
          range of 4: pivot 4 -> left 0, right 3
            range of 3: pivot 5 -> left 0, right 2
              range of 2: pivot 6 -> left 0, right 1
  comparisons: 28

sorted input 0..7, MIDDLE-element pivot
  range of 8: pivot 3 -> left 3, right 4
    range of 3: pivot 1 -> left 1, right 1
    range of 4: pivot 5 -> left 1, right 2
      range of 2: pivot 6 -> left 0, right 1
  comparisons: 13

comparisons on sorted input of size n
       n      first     middle
    1000     499500       7987
    2000    1999000      17964
    4000    7998000      39917
```

The first-pivot trace is a staircase, n − 1 levels deep, doing 7 + 6 + … + 1 = 28 comparisons.
That sum is n(n−1)/2, which is `O(n²)`. In the table, each time `n` doubles, the first-pivot
count goes up by a ratio of about 4, the signature of `n²`. The middle-pivot count goes up
by a ratio of slightly more than 2, which is `n log n`. The starter's warning:

<!-- starter: project/floor-02-starter/hero/Sort.cpp -->
```cpp
// Tips for the Pivot Wraith:
//   * If you pick the FIRST element as your quicksort pivot, a sorted
//     input becomes O(n^2). The `benchmark sort --bad-pivot --sorted`
//     harness exists to show you exactly that.
```

The middle element isn't bulletproof. An input could be built so that every middle is a bad
pivot, and then the worst case is still `O(n²)`. It does defeat sorted and reverse-sorted
data, which is the shape real inventories tend to have. The `benchmark sort --sorted --bad-pivot` rows
in lab question 4 on the floor page show the same staircase in real time.

<div class="callout lore" markdown="1">
<p class="callout-title">The Pivot Wraith</p>

The Wraith never crashes your program. It just waits for a sorted inventory and a lazy
pivot. Every answer is still correct; it just takes far longer to arrive.
</div>

---

## 3. Comparators and `std::sort`

ODS §11.1 sorts with `compare(a, b)`, which returns a negative number, zero or a positive
number: three answers. The floor's comparators answer one yes-or-no question:

<!-- starter: project/floor-02-starter/hero/Sort.h -->
```cpp
// A Comparator takes two Items and returns true iff the first should
// come before the second in the sorted order. This is the SAME shape
// as the third argument to std::sort — so your mergeSort and quicksort
// accept the exact same lambdas that std::sort does. That's the whole
// point of taking a comparator: one sort routine, every ordering.
```

Turning a three-way compare into a comparator takes one line, `compare(a, b) < 0`. Going the
other way takes two calls: if `cmp(a, b)` and `cmp(b, a)` are both false, `a` and `b` are
tied. Here is one program using both styles, and a lambda, with `std::sort` and
`std::stable_sort`:

<!-- example: floor-02/comparators.cpp -->
```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

struct Adventurer {
    std::string name;
    int level;
};

// ODS style: a three-way compare. Negative, zero, or positive.
int compareLevel(const Adventurer& a, const Adventurer& b) {
    return a.level - b.level;
}

// C++ style: a yes/no question. "Should a come before b?"
bool levelBefore(const Adventurer& a, const Adventurer& b) {
    return compareLevel(a, b) < 0;
}

void show(const std::string& label, const std::vector<Adventurer>& party) {
    std::cout << label;
    for (const Adventurer& a : party) {
        std::cout << " " << a.name << "(" << a.level << ")";
    }
    std::cout << "\n";
}

int main() {
    std::vector<Adventurer> party = {
        {"Fen", 7}, {"Bryn", 3}, {"Eve", 5}, {"Ash", 2}, {"Dax", 3}, {"Cole", 5}};
    show("start:       ", party);

    std::sort(party.begin(), party.end(), levelBefore);       // a named function
    show("by level:    ", party);

    std::sort(party.begin(), party.end(),
              [](const Adventurer& a, const Adventurer& b) { return a.name < b.name; });
    show("by name:     ", party);

    // Now sorted by name. A STABLE sort by level keeps name order inside each tie.
    std::stable_sort(party.begin(), party.end(),
                     [](const Adventurer& a, const Adventurer& b) { return a.level > b.level; });
    show("level desc:  ", party);
    return 0;
}
```

<!-- output: floor-02/comparators.out -->
```text
start:        Fen(7) Bryn(3) Eve(5) Ash(2) Dax(3) Cole(5)
by level:     Ash(2) Bryn(3) Dax(3) Eve(5) Cole(5) Fen(7)
by name:      Ash(2) Bryn(3) Cole(5) Dax(3) Eve(5) Fen(7)
level desc:   Fen(7) Cole(5) Eve(5) Bryn(3) Dax(3) Ash(2)
```

A **lambda**, `[](params) { body }`, is a function written right where it's needed. The `[]`
is the capture list, which stays empty this week. A lambda, a named function and a
`std::function` like the floor's `Comparator` can all be passed as the third argument.

Read the last line. The party was in name order before the `std::stable_sort`, so within
each tied level the names are still alphabetical: Cole before Eve, Bryn before Dax. That is
the standard trick for "sort by level, then by name": sort by the second key first, then
stable-sort by the first. `std::sort` makes no promise about ties, so it can't be trusted
to do that. Even if it happens to keep ties in order on a small test, it makes no promise.

Two rules for every comparator:

- **Use strict `<` or `>`, never `<=`.** A comparator must say "no" when asked whether an
  item comes before an equal item. Passing `<=` to `std::sort` is undefined behaviour, and
  it can also swap the outcome of your tie test in section 1.
- **Descending order needs no new comparison logic.** The starter's Friday hint shows the
  pattern: wrap the ascending comparator and swap its arguments.

---

## 4. Stable and in-place, side by side

A sort is **in-place** if it rearranges the vector without copying it into a second
array. (Quicksort's recursion still uses some stack space, but no second array.)

| Sort | Stable? | In-place? | Average | Worst |
|---|---|---|---|---|
| Your `mergeSort` (ties from the left) | Yes | No, `O(n)` scratch | `O(n log n)` | `O(n log n)` |
| ODS's printed `merge()` | No, ties take from the right | No | `O(n log n)` | `O(n log n)` |
| Your `quicksort` (middle pivot) | No | Yes | `O(n log n)` | `O(n²)` |
| `std::sort` | Not guaranteed | Yes | `O(n log n)` | `O(n log n)` |
| `std::stable_sort` | Yes | No, uses a scratch buffer | `O(n log n)` | `O(n log n)` with its buffer |

`std::sort` avoids quicksort's `O(n²)` worst case by switching algorithms when its
recursion gets too deep, as the starter notes. That is why it's the production choice even
though it isn't stable.

---

## If you're coming from Python

| Python | C++ this week | Notes |
|---|---|---|
| `party.sort(key=lambda a: a.level)` | `std::sort(v.begin(), v.end(), cmp)` | Python asks *what to compare* (a key per item). C++ asks *how two items compare*. |
| `sorted(party, key=lambda a: a.name)` | copy the vector, then sort the copy | `sorted` returns a new list; `std::sort` changes the vector it's given. |
| `party.sort(key=lambda a: a.level, reverse=True)` | a comparator using `>` | Python's `reverse=True` still keeps ties in their original order. |
| Python's sort | `std::stable_sort` | Python's sort is guaranteed stable. `std::sort` is not. |
| `functools.cmp_to_key(lambda a, b: a.level - b.level)` | `compare(a, b) < 0` | `cmp_to_key` turns an ODS-style three-way compare into a key. |

Python's guarantee spoils you: sort by name, then by level, and the ties come out in name
order for free. In C++ you have to ask for stability by choosing the sort.

---

## Before you walk in

You should be able to answer each of these in one sentence:

1. What does it mean for a sort to be stable?
2. On a tie, which half does ODS's printed `merge()` take from, and why does that break stability?
3. With a comparator that returns `bool`, how can you tell that two items are tied?
4. Why does a first-element pivot make quicksort `O(n²)` on already-sorted input?
5. Why is `std::stable_sort`, not `std::sort`, the right call for "sort by level, then by name"?
6. Which of your two sorts is in-place, and what does the other one use instead?

---

*Code and figures quoted from* Open Data Structures (in C++) *by Pat Morin are used under [CC BY](https://opendatastructures.org/); see [opendatastructures.org](https://opendatastructures.org/).*

*These Field Notes are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
