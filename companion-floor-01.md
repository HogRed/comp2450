---
title: The Scrying Well — Field Notes
permalink: /companion/floor-01/
---

# Field Notes · The Scrying Well

*Read with ODS §1.3.1, §1.3.3, §1.4 and §1.5 for Big-O. These notes cover the searches themselves, which the book doesn't.*

The book gives you the language for cost: logarithms, Big-O, worst case. It never sits
down and searches a list. These notes walk through each of this week's three searches: what
it does, what it costs, and where it breaks. They show traces and patterns, never the
finished functions. Those are yours to write in `bestiary/Search.cpp`.

---

## 1. Linear search, and why its cost is O(n)

Here is the contract, straight from the starter's header:

<!-- starter: project/floor-01-starter/bestiary/Search.h -->
```cpp
// Linear scan over the bestiary.
//   Returns: pointer into the vector at the matching Monster, or nullptr.
//   Pre:     none — works on any order.
//   Big-O:   O(n) worst case.
const Monster* linearSearch(const std::vector<Monster>& bestiary,
                            const std::string&         name);
```

Linear search is what you'd do with a paper list: start at the top, compare each name to
the one you want, and stop at a match. Fall off the end, and you return `nullptr`.

Three things in that contract are worth slowing down for.

**It returns a pointer, not a `Monster`.** A pointer can point *into* the vector at the
real entry, and it has a built-in "nothing" value. A function that returned a `Monster` by
value would have no honest way to say "not found."

**"Pre: none."** Linear search makes no assumptions about order, because it looks at
everything. That is the whole difference between this function and the next two.

**"O(n) worst case."** Count the comparisons. If the name you want is first, you do one.
If it is last, or not there at all, you do `n`, one per entry. ODS §1.5 says a worst-case
bound is a promise that the operation *never* takes longer, so we quote the worst case:
`n` comparisons. ODS §1.3.3 then tells you to throw away the constant (how long one string
comparison takes on your machine) and keep the shape: the work grows in step with `n`.
Double the bestiary, double the worst-case work. That is `O(n)`.

The average doesn't rescue it: a name equally likely to be anywhere costs about `n/2`
comparisons, which is still a straight line, still `O(n)`.

---

## 2. Binary search, iteratively: the lo/mid/hi halving

Binary search plays *guess my number*. Look at the middle entry. If it's the one you want,
stop. If the thing you want is smaller, you can discard the middle *and everything to its
right*. If it's bigger, discard the middle and everything to its left. Each look throws
away half of what remains.

Here it is on a sorted array of fifteen integers, searching for 44 and then for 20 (which
isn't there). The search keeps two indices, `lo` and `hi`, marking the part of the array
still in play, and probes `mid`, halfway between them:

<!-- output: floor-01/halving.out -->
```text
index:  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14
value:  3  7 11 14 18 23 27 31 36 40 44 49 53 58 62

search for 44 in the sorted array
  probe 1: lo=0 hi=14 mid=7 a[mid]=31  -> too small, lo = mid + 1
  probe 2: lo=8 hi=14 mid=11 a[mid]=49  -> too big, hi = mid - 1
  probe 3: lo=8 hi=10 mid=9 a[mid]=40  -> too small, lo = mid + 1
  probe 4: lo=10 hi=10 mid=10 a[mid]=44  -> equal, found at index 10

search for 20 in the sorted array
  probe 1: lo=0 hi=14 mid=7 a[mid]=31  -> too big, hi = mid - 1
  probe 2: lo=0 hi=6 mid=3 a[mid]=14  -> too small, lo = mid + 1
  probe 3: lo=4 hi=6 mid=5 a[mid]=23  -> too big, hi = mid - 1
  probe 4: lo=4 hi=4 mid=4 a[mid]=18  -> too small, lo = mid + 1
  lo=5 > hi=4: range empty, not found
```

Read the `lo` and `hi` columns. The range in play goes 15 cells, then 7, then 3, then 1.
Four probes, whether the answer is found or not. A linear search for 44 would have checked
eleven cells.

That four is not a coincidence. ODS §1.3.1 describes the logarithm as the number of times
you can divide by 2 before you're down to one, and uses binary search as its example: with
`n` items there are at most `n + 1` possible answers (each position, plus "absent"), so
binary search needs at most ⌈log₂(n + 1)⌉ comparisons. For `n = 15` that is ⌈log₂ 16⌉ = 4.
For the benchmark's largest bestiary, `n = 100,000`, it is 17. Each probe costs a constant
amount, so binary search is `O(log n)`.

This trace uses `int` and a *closed* range: `hi` is the last index still in play, and the
loop runs while `lo <= hi`. The search ends when the range is empty, which in a closed
range means `lo` has passed `hi`. Your starter asks you to choose that convention on
purpose, and it warns you about a trap the trace above can't show:

<!-- starter: project/floor-01-starter/bestiary/Search.cpp -->
```cpp
    // Think before you type:
    //   - Decide your invariant FIRST, then write code: does `high` mean
    //     "the last valid index" (closed range, [low, high]) or "one past
    //     the last valid index" (half-open, [low, high))? Pick one. Every
    //     off-by-one bug starts with mixing the two.
    //   - `std::size_t` is UNSIGNED. If your search range shrinks to empty
    //     and you compute `high - 1`, does that value wrap around to a
    //     huge number? Try in your head: what happens on `search Aardvark`
    //     when Aardvark comes before every monster? Does your loop end?
    //   - A name comparison has THREE outcomes: equal, less, greater. Each
    //     goes in a different direction. If you collapse two branches into
    //     one (e.g., an `if/else` instead of three cases), you've probably
    //     broken binary search. Write all three explicitly.
```

Take the unsigned warning seriously. In the trace, `hi` is an `int`, so if a search walked
off the left edge, `hi` would become -1 and `lo <= hi` would be false. A `std::size_t`
can't hold -1. Subtracting 1 from an unsigned 0 wraps around to the largest value the type
can hold, so the loop condition stays true and the next probe reads far outside the
vector. Either a half-open range or a check before you subtract avoids it. Pick one
deliberately.

Your real search compares `std::string` names, not integers. The `<` operator on strings
compares them alphabetically, character by character, so a `std::string` holding Goblin is
less than one holding Lich. (Two bare quoted literals are `const char*` pointers, so `<`
compares addresses, not text.) It is also case-sensitive (every capital sorts before every
lowercase letter), which is why `search goblin` fails this week.

---

## 3. Why the input must be sorted, with a concrete wrong answer

Every discard in section 2 rested on one belief: *everything left of `mid` is smaller than
`a[mid]`, and everything right of it is bigger.* That belief is only true if the array is
sorted. Binary search never checks it. It simply acts on it.

Here are the same fifteen values, shuffled, and the same search for 44:

<!-- output: floor-01/unsorted.out -->
```text
index:  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14
value: 27 62 44  3 53 18 58 14 36  7 49 23 40 11 31

binary search for 44 (input NOT sorted)
  probe 1: lo=0 hi=14 mid=7 a[mid]=14  -> too small, lo = mid + 1
  probe 2: lo=8 hi=14 mid=11 a[mid]=23  -> too small, lo = mid + 1
  probe 3: lo=12 hi=14 mid=13 a[mid]=11  -> too small, lo = mid + 1
  probe 4: lo=14 hi=14 mid=14 a[mid]=31  -> too small, lo = mid + 1
  result: not found

scan every cell instead: 44 is at index 2
```

The very first probe sees 14, concludes 44 must be to the right, and discards indices 0
through 7. The 44 at index 2 is thrown away on probe one and never looked at again. The
search then works correctly on the half it kept and reports, confidently, that 44 doesn't
exist.

<div class="callout lore" markdown="1">
<p class="callout-title">The Unsorted Lich</p>

This is the creature in the floor page's Bestiary. It doesn't attack; it just lies, and the
lie looks exactly like a normal "not found." The only defence is to make sure the
precondition holds *before* binary search runs.
</div>

In the game, that defence is already wired in. `main.cpp` sorts the bestiary once,
right after loading it and before you can type a single command:

<!-- starter: project/floor-01-starter/main.cpp -->
```cpp
    // Uphold binarySearch's precondition BEFORE the player can run any
    // search. This is the Unsorted Lich's banishment. If you ever doubt
    // whether binary search requires sorted input, comment this line out
    // and try `search Wraith`. (Then restore it.)
    sortBestiary(bestiary);
```

Notice who is responsible. `binarySearch` states a precondition ("bestiary MUST be sorted
ascending by name"), and the *caller* keeps it. To check it while learning, do it *once*,
in `main.cpp` right after `sortBestiary(bestiary);`: an `assert` around `std::is_sorted`
(from `<algorithm>`), given a comparison that orders two monsters by name, since `Monster`
has no `<` of its own. Never put that check inside the search: it scans every entry, so it
would make binary search `O(n)`. Lab question 4 has you remove the sort and watch the lie.

---

## 4. The recursive form and the private-helper pattern

Binary search has a natural recursive description: *to search a range, probe the middle;
if that isn't it, search the half that could still hold it.* The trouble is the public
signature. Callers pass in a vector and a name, but the recursion needs to say *which
range*, and range isn't part of the public signature. The starter's answer:

<!-- starter: project/floor-01-starter/bestiary/Search.cpp -->
```cpp
    // TODO Floor 1 (Fri): same contract as binarySearch, but recursive.
    //   Recommended pattern: write a `static` helper in this file with extra
    //   (low, high) parameters, and have this public function call it with
    //   the initial range. Same precondition: bestiary must be sorted.
```

So you write two functions. The public one keeps the clean signature and does one thing:
calls the helper with the starting range. The helper carries the range and does the real
work. Here is the same pattern on a different problem, finding the largest value in a
vector by splitting it in half:

<!-- example: floor-01/helper.cpp -->
```cpp
#include <iostream>
#include <string>
#include <vector>

// The private helper: it carries the range [lo, hi] and the depth.
// `static` gives it internal linkage, so no other .cpp file can call it.
static int largestIn(const std::vector<int>& v, std::size_t lo,
                     std::size_t hi, int depth) {
    std::cout << std::string(depth * 2, ' ') << "largestIn(" << lo << ", " << hi << ")\n";
    if (lo == hi) {
        return v[lo];                    // base case: one cell, nothing to compare
    }
    std::size_t mid = lo + (hi - lo) / 2;
    int left  = largestIn(v, lo, mid, depth + 1);       // strictly smaller range
    int right = largestIn(v, mid + 1, hi, depth + 1);   // strictly smaller range
    return left > right ? left : right;
}

// The public function: the signature callers see. No range parameters.
int largest(const std::vector<int>& v) {
    return largestIn(v, 0, v.size() - 1, 0);  // caller guarantees v is not empty
}

int main() {
    std::vector<int> hp = {12, 40, 7, 33, 25};
    int best = largest(hp);
    std::cout << "largest = " << best << "\n";
    return 0;
}
```

<!-- output: floor-01/helper.out -->
```text
largestIn(0, 4)
  largestIn(0, 2)
    largestIn(0, 1)
      largestIn(0, 0)
      largestIn(1, 1)
    largestIn(2, 2)
  largestIn(3, 4)
    largestIn(3, 3)
    largestIn(4, 4)
largest = 40
```

Three things carry over directly to your recursive binary search.

**A base case you can answer without looking further.** Here it is a one-cell range. Yours
has two ways to stop: the probe matches, or the range is empty.

**Every recursive call gets a strictly smaller range.** Check the indentation: every child
call's range sits inside its parent's and is shorter. If a call can ever receive the same
range it was given, it recurses forever and the program dies with a stack overflow.

**`static` on the helper.** On a free function, `static` has nothing to do with classes.
It gives the function *internal linkage*: the name is private to this `.cpp` file. Another
file can have its own helper with the same name and the linker won't complain.

There is one important difference, and it is the reason this example costs more than your
search. `largestIn` has to look at *both* halves, because the largest value could be
anywhere, so it touches every cell: `O(n)`. Binary search looks at the middle and then
recurses into *only one* half. One call per level, about log₂ n levels: `O(log n)`, the
same as the loop. That also keeps the recursion shallow: at `n = 100,000` you're about 17
calls deep, which is no strain on the stack.

---

## 5. Reading the benchmark table, tying back to ODS §1.3.3

The `benchmark` command is already written. It builds a synthetic bestiary of size `N`,
sorts it, and times all three of your searches. Before you trust its numbers, read what
it chose to measure:

<!-- starter: project/floor-01-starter/bestiary/Bench.cpp -->
```cpp
    // Two worst-case queries for the comparison:
    //   - "last" forces linearSearch to walk the entire vector
    //   - "absent" forces every algorithm to confirm the miss
    // Best case ("first element") would mislead you — linearSearch wins
    // in one step. We want the shape of the growth curve, which shows up
    // in worst-case comparisons.
```

That is ODS §1.5's worst-case idea, made concrete: the benchmark picks the queries that
make each search work hardest. The sort happens once, outside the timed part.

The floor page shows two example rows for `N = 10,000`. Your own numbers will be
different, and in Visual Studio's default Debug build they will be much bigger. That
doesn't matter, and ODS §1.3.3 explains why. A real running time depends on constants (how
fast this machine compares two strings, how much a function call costs) that change from
machine to machine and build to build. Big-O deliberately drops those constants and keeps
the *growth*. So read your table by asking how each column *changes* as `N` goes up by ten,
not what the numbers are:

- **`linear`** should grow roughly tenfold each time `N` grows tenfold. That is `O(n)`.
- **`binary`** and **`recursive`** should barely move. Going from 10,000 to 100,000 adds
  only about three probes. That is `O(log n)`.
- **At small `N`** the gap is small, and on some machines linear may even win. ODS §1.3.3
  makes the same point with its 15n versus 2n log n comparison: the algorithm with the
  better Big-O wins *for large enough n*, not necessarily for every n. At `N = 10`, the
  constants are most of the cost.

Lab question 5 asks about iterative versus recursive. They make the same comparisons, so
any difference comes from the constants: each recursive call has to set up and tear down a
stack frame, and a loop doesn't. That overhead is paid once per level, so the gap grows
slowly with `log N`, but the *ratio* between the two columns should stay roughly constant.

---

## If you're coming from Python

| Python | C++ this week | Notes |
|---|---|---|
| `target in names` | `linearSearch` | Python's `in` on a list scans front to back: `O(n)`. |
| `names.index(target)` | `linearSearch` | Raises `ValueError` when missing; the C++ version returns `nullptr` instead. |
| `bisect.bisect_left(names, target)` | `binarySearch` | Needs a sorted list. Returns where the target *would* go, so you still check `i < len(names) and names[i] == target`. |
| `names.sort()` | `sortBestiary(bestiary)` | Upholds the precondition. Both sort in place. |
| a nested `def` or `_helper` with extra arguments | a `static` helper in `Search.cpp` | Python marks "private" by convention; C++ `static` makes the helper truly invisible to other files. |

`bisect` won't warn you about an unsorted list either. The Lich lives in Python too.

---

## Before you walk in

You should be able to answer each of these in one sentence:

1. Why does linear search take `n` comparisons in the worst case, and which two queries cause it?
2. In a closed range `[lo, hi]`, what condition tells binary search the range is empty?
3. Why can binary search on an unsorted list report "not found" for a value that is present?
4. What goes wrong if you subtract 1 from a `std::size_t` that holds 0?
5. Why does the recursive binary search need a helper function, and what does `static` do to it?
6. Why might linear search beat binary search at `N = 10` but not at `N = 100,000`?

---

*These Field Notes are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
