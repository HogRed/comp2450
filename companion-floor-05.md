---
title: The Eye of Scrying — Field Notes
permalink: /companion/floor-05/
---

# Field Notes · The Eye of Scrying

*This is the reading for Floor 5. ODS never discusses iterators.*

ODS walks its lists with raw node pointers and never builds an iterator, so these notes are
the whole reading. Their own example is a `Countdown` range that counts instead of storing
anything; they quote `hero/Chain.h` but never fill in the bodies you write there.

---

## 1. What an iterator is, and its five typedefs

An **iterator** is a small object that marks one position in a sequence. It can do three
kinds of thing: read the element at its position (`*it`), move (`++it`), and compare itself
with another position (`it == other`). A raw pointer into an array already does all three,
and iterators are that idea made into a class, so the same three moves can work on a
linked chain, a tree, or something that stores nothing at all.

Your `Chain<T>::iterator` wraps a `Node*`. It begins with five type names:

<!-- starter: project/floor-05-starter/hero/Chain.h -->
```cpp
        using iterator_category = std::bidirectional_iterator_tag;
        using value_type        = T;
        using difference_type   = std::ptrdiff_t;
        using pointer           = T*;
        using reference         = T&;
```

The standard library never looks inside your iterator. It asks
`std::iterator_traits<It>`, which reads these five names:

- **`iterator_category`**: how the iterator can move (section 5).
- **`value_type`**: the element type, `T`.
- **`difference_type`**: the signed type for "how many steps apart", which `std::distance`
  returns.
- **`pointer`** and **`reference`**: what `->` and `*` hand back.

Those two operators ship written:

<!-- starter: project/floor-05-starter/hero/Chain.h -->
```cpp
        reference operator*()  const { return p_->data; }
        pointer   operator->() const { return &p_->data; }
```

`operator*` returns `T&`, a reference to the `data` inside the node, not a copy. That is
what lets `*it = "x"` change the element in the chain, and it saves copying a
`std::string` every time you read one. `operator->` returns the element's *address*.
For `it->name`, C++ calls `operator->()` and then applies `->name` to the pointer it got
back, so `it->name` means `(*it).name`.

You write the operators that move and compare. Two of them share a name: `++it`
(**pre-increment**) moves and returns the iterator itself, already moved; `it++`
(**post-increment**) moves too, but returns the position it had *before*. The unused `int`
parameter in `operator++(int)` is only a marker that tells the compiler which is which.
Prefer `++it` in your own loops, since it never needs that extra copy.

---

## 2. `begin`, `end`, and how range-`for` works

A container hands out two iterators. `begin()` marks the first element. `end()` marks
**one past the last** element: a position that holds nothing and must never be
dereferenced. The starter explains what that means for a chain:

<!-- starter: project/floor-05-starter/hero/Chain.h -->
```cpp
    // The "end" iterator points ONE PAST the last element. For a
    // null-terminated chain, that's nullptr — there's no real node beyond
    // the tail. Loops run while `it != end`, advancing via ++.  We pass
    // `this` so the iterator can find the tail in operator-- when
    // walking backward from end (see iterator::operator--).
```

The pair `[begin, end)` is a **half-open range**: it includes `begin`'s element and
excludes `end`. That choice makes three things simple. The loop test is just `!=`. An
empty container needs no special case, because then `begin() == end()` and the loop never
runs. And the number of elements is the number of `++` steps from one to the other.

`Countdown` shows all of this without any nodes. `Countdown(5)` produces 5, 4, 3, 2, 1 by
counting down; its `end()` is the position holding 0, one step past the 1:

<!-- example: floor-05/countdown.cpp -->
```cpp
#include <algorithm>
#include <cstddef>
#include <iostream>
#include <iterator>

// A range that holds no elements at all. Countdown(5) produces 5 4 3 2 1
// by counting; there is no array and there are no nodes behind it.
class Countdown {
public:
    class iterator {
    public:
        // Input, not forward: two equal iterators each hold their OWN copy
        // of the number, so *a and *b are never the same object. The forward
        // rung promises they are. std::istream_iterator is input for the
        // same reason.
        using iterator_category = std::input_iterator_tag;
        using value_type        = int;
        using difference_type   = std::ptrdiff_t;
        using pointer           = const int*;
        using reference         = const int&;

        explicit iterator(int n) : n_(n) {}

        reference operator*() const { return n_; }
        pointer   operator->() const { return &n_; }

        iterator& operator++()    { --n_; return *this; }        // count down by one
        iterator  operator++(int) { iterator old = *this; --n_; return old; }

        bool operator==(const iterator& other) const { return n_ == other.n_; }
        bool operator!=(const iterator& other) const { return n_ != other.n_; }

    private:
        int n_;
    };

    explicit Countdown(int from) : from_(from) {}

    iterator begin() const { return iterator(from_); }
    iterator end()   const { return iterator(0); }   // one past the 1: the 0 is never printed

private:
    int from_;
};

int main() {
    Countdown bells(5);

    std::cout << "range-for: ";
    for (int n : bells) std::cout << n << ' ';
    std::cout << "\n";

    // What the compiler turns that range-for into (C++17), written out by hand:
    std::cout << "by hand:   ";
    {
        auto&& range = bells;
        auto first = range.begin();
        auto last  = range.end();
        for (; first != last; ++first) {
            int n = *first;
            std::cout << n << ' ';
        }
    }
    std::cout << "\n";

    // std::find needs only ==, ++ and * from the iterator.
    Countdown::iterator hit = std::find(bells.begin(), bells.end(), 3);
    if (hit != bells.end()) std::cout << "find 3: found " << *hit << "\n";

    Countdown::iterator miss = std::find(bells.begin(), bells.end(), 9);
    if (miss == bells.end()) std::cout << "find 9: got end(), so not there\n";

    // std::find_if takes a test (a lambda) instead of a value.
    int limit = 3;
    auto under = std::find_if(bells.begin(), bells.end(),
                              [limit](int n) { return n < limit; });
    if (under != bells.end()) std::cout << "first below " << limit << ": " << *under << "\n";

    std::cout << "distance(begin, end): "
              << std::distance(bells.begin(), bells.end()) << "\n";
    return 0;
}
```

<!-- output: floor-05/countdown.out -->
```text
range-for: 5 4 3 2 1 
by hand:   5 4 3 2 1 
find 3: found 3
find 9: got end(), so not there
first below 3: 2
distance(begin, end): 5
```

The "by hand" block is what a **range-based `for`** means. The compiler calls `begin()` and
`end()` once each, then loops while `first != last`, doing `*first` for the loop variable
and `++first` after each pass. Any type whose `begin()` and `end()` return something with
`!=`, prefix `++` and `*` works in a range-`for`. (Written `for (const int& n : bells)`, the
loop variable would be a reference to `*first` rather than a copy.)

---

## 3. `const_iterator`, and why not `const iterator`

Walk a chain you received as `const Chain<T>&` and the compiler must call a `const`
`begin()`. That function shouldn't return a plain `iterator`. An `iterator`'s `*` returns
`T&`, so whoever held one could write into a chain they were promised they could only
read. So `Chain` has a second type whose `*` and `->` hand out read-only access:

<!-- starter: project/floor-05-starter/hero/Chain.h -->
```cpp
        using pointer           = const T*;
        using reference         = const T&;
```

Why not just write `const iterator`? Because the `const` lands on the wrong thing.
`const Chain<T>::iterator it` makes the *iterator* unchangeable: `++it` won't compile,
because `operator++` isn't a `const` member. But `operator*` *is* a `const` member, and
it still returns `T&`, so `*it = x` compiles and writes into the chain. You get a
position that can't move, pointing at data that can still change. That's the iterator
version of `T* const`. A `const_iterator` is the version of `const T*`: it moves freely,
but the data it reaches is read-only. Walking a read-only container needs the second.

The two types convert in one direction only:

<!-- starter: project/floor-05-starter/hero/Chain.h -->
```cpp
        // Allow implicit iterator → const_iterator (the SAFE direction).
        const_iterator(const iterator& it) : p_(it.node()), owner_(it.owner()) {}
```

Giving up write access is safe; gaining it back is not, so there is no reverse conversion.
`cbegin()` and `cend()` return `const_iterator` even on a non-`const` chain, for code that
only reads and wants the compiler to hold it to that.

---

## 4. `std::find` and `std::find_if` on our containers

The algorithms in `<algorithm>` never take a container. They take an iterator pair
`(first, last)`, and so they work on anything that hands one out.

- **`std::find(first, last, value)`** returns an iterator to the first element `== value`.
- **`std::find_if(first, last, test)`** returns an iterator to the first element for which
  `test(element)` is `true`.

If nothing matches, both return `last`. That is the only "not found" signal, so always
compare the result with `last` before you dereference it, as `countdown.cpp` does for 9.

`std::find` needs `==` on the *element* type. That's fine for `int` or `std::string`, but
an `Item` or a `Monster` has no `==`, and you rarely want to match the whole struct anyway:
you want "the one whose `name` is ...". That is what `find_if` is for. Its test is
usually a **lambda**, a small unnamed function written in place:
`[limit](int n) { return n < limit; }`. The square brackets list the local variables the
lambda may use. `[limit]` copies `limit` in; `[&limit]` would refer to the original
instead of copying it.

The same line works on every container this floor, because a `Bag<T>` hands out
`std::vector`'s iterators and a `Chain<T>` hands out yours. Neither algorithm knows or cares
which one it was given.

<div class="callout lore" markdown="1">
<p class="callout-title">The blindfold</p>

Sister Vael has never seen a shelf. She asks the lens only to step, to show, and to say
when it has reached the end.
</div>

---

## 5. The category ladder

Not every iterator can do the same moves. The five **iterator categories** name what an
iterator promises. Four form a ladder, listed here from the bottom rung up; each rung can do
everything the rungs below it can, plus more:

| Category | Adds | Examples |
|---|---|---|
| **input** | read `*it`, `++it`, `==` / `!=`; only one pass guaranteed | `std::istream_iterator`, `Countdown::iterator` |
| **forward** | many passes: copies of an iterator walk the same elements, and equal iterators refer to the same element | `std::forward_list` |
| **bidirectional** | `--it` | `std::list`, `Chain<T>` |
| **random access** | jumps in O(1): `it + n`, `it - n`, `it2 - it1`, `it[n]`, `<` | `std::vector`, `Bag<T>`, raw pointers |

The fifth, the **output iterator**, sits off to the side. It only writes: `*it = x`, then
`++it`. `std::back_inserter(v)` is one; each assignment through it calls `v.push_back`.

An iterator declares its rung through `iterator_category`. `Chain<T>`'s says
`std::bidirectional_iterator_tag`, so it is also a forward and an input iterator, but not
random access. The library trusts the tag; nothing checks that the operators behind it
work.

Every algorithm documents the lowest rung it accepts: `std::find` needs input,
`std::reverse` needs bidirectional, `std::sort` needs random access. Some algorithms use
the tag to pick a strategy. `std::distance` on a random-access pair is one subtraction; on a
`Chain` it has to count `++` steps one at a time, O(n).

`Countdown`'s comment explains why it stops at input: two equal copies of its iterator
each hold their own number, so they don't refer to the same object.

---

## 6. `operator--`, `rbegin`/`rend`, and one `printLog`

`operator--` makes the iterator bidirectional. The starter's TODO spells out the one subtle
case:

<!-- starter: project/floor-05-starter/hero/Chain.h -->
```cpp
        // TODO Floor 5 (Friday) — retreat to the previous node.  Needed
        // by std::reverse and by std::reverse_iterator (rbegin/rend).
        //
        // The subtle bit: when *this is end() (p_ == nullptr), we still
        // need to step back to the LAST node — but there's no `nullptr->prev`
        // to follow.  That's why iterators carry an owner_ pointer to
        // their Chain: when p_ is null, hop to owner_->tail_ instead.
```

With `--` in place, the library can walk your chain backward for you. `rbegin()` and
`rend()` ship written:

<!-- starter: project/floor-05-starter/hero/Chain.h -->
```cpp
    reverse_iterator       rbegin()        { return reverse_iterator(end()); }
    reverse_iterator       rend()          { return reverse_iterator(begin()); }
```

A `std::reverse_iterator` wraps one of your iterators, called its **base**, and swaps
directions: its `++` calls the base's `--`. Its `*` steps a copy of the base back one place
and reads there. That is how `rbegin()`, built from `end()`, reads the *last* element,
and why `rend()`, built from `begin()`, is one before the first: a half-open range again,
walked the other way.

The starter's `printLog` in `hero/Hero.h` is now a function template on the iterator type:

<!-- starter: project/floor-05-starter/hero/Hero.h -->
```cpp
template <typename It>
void printLog(It first, It last, std::size_t n, const char* label, std::size_t total) {
    if (first == last) {
        std::cout << "  (the chain is empty — nothing to remember yet)\n";
        return;
    }
    std::size_t printed = 0;
    for (It it = first; it != last && (n == 0 || printed < n); ++it, ++printed) {
        std::cout << "  " << std::setw(2) << std::right
                  << (printed + 1) << ".  " << *it << "\n";
    }
    std::cout << "  (" << label << "; chain length " << total << ")\n";
}
```

Read what the body asks of `It`: `==`, `!=`, `++`, `*`. Nothing else. `main.cpp` calls it
twice:

<!-- starter: project/floor-05-starter/main.cpp -->
```cpp
                        printLog(hero.eventLog.rbegin(), hero.eventLog.rend(),
                                 n, "oldest first", hero.eventLog.size());
```

<!-- starter: project/floor-05-starter/main.cpp -->
```cpp
                    printLog(hero.eventLog.begin(),  hero.eventLog.end(),
                             n, "newest first", hero.eventLog.size());
```

The compiler deduces `It` from the arguments, so these two calls stamp two different
`printLog`s: one where `It` is `Chain<std::string>::iterator`, one where it is
`Chain<std::string>::reverse_iterator`.

---

## 7. Reading the `std::sort` error

Here is a program that sorts a `Chain<int>`:

<!-- example: floor-05/sort-chain.cpp -->
```cpp
// expect: compile-error
// include: project/floor-05-starter/hero
#include <algorithm>

#include "Chain.h"

int main() {
    dungeon::Chain<int> rolls;
    rolls.push_back(30);
    rolls.push_back(10);
    rolls.push_back(20);

    std::sort(rolls.begin(), rolls.end());
    return 0;
}
```

The first two lines are markers for our build script; line 13 is the `std::sort` call. This
is what Visual Studio prints, with the long path to its library headers cut down to the
file name:

<!-- output: floor-05/sort-chain.err -->
```text
algorithm(9085): error C2676: binary '-': 'const _RanIt' does not define this operator or a conversion to a type acceptable to the predefined operator
        with
        [
            _RanIt=dungeon::Chain<int>::iterator
        ]
...
algorithm(9085): note: the template instantiation context (the oldest one first) is
sort-chain.cpp(13): note: see reference to function template instantiation 'void std::sort<dungeon::Chain<int>::iterator>(const _RanIt,const _RanIt)' being compiled
...
algorithm(9085): error C2672: 'std::_Sort_unchecked': no matching overloaded function found
...
```

Use the same three passes as for any template error:

1. **Find the first `error` line** (`C2676`). It names, in quotes, an operation that
   `std::sort` tried to use, and says your iterator type doesn't define it.
2. **Fill in the blank.** `_RanIt` is the name `std::sort` gave its template parameter, and
   it is the only place the category appears: *Ran* for random access. Visual Studio never
   writes "random access" in words. The `with [ ... ]` block says what `_RanIt` was this time:
   your `Chain<int>::iterator`.
3. **Trace back to your line.** The instantiation context leads to `sort-chain.cpp(13)`,
   the call. The error is reported inside `<algorithm>`, but the library isn't wrong. It
   was handed an iterator from too low a rung.

The second error, `C2672`, is a knock-on effect of the first. (Sorting a `Bag<int>` *does*
compile: its iterator is random access.)

---

## If you're coming from Python

| Python | C++ this week | Notes |
|---|---|---|
| `__iter__` | `begin()` (and `end()`) | Python hands back one object; C++ hands back two positions. |
| `__next__` | `*it` then `++it` | Python reads and advances in one call; C++ splits them. |
| `raise StopIteration` | `it == end()` | Python signals the end by raising. C++ compares the iterator with a past-the-end iterator; the loop keeps going while they are `!=`. |
| `for x in xs:` | `for (auto x : xs)` | Both are shorthand; see the rows below. |
| `it = iter(xs)` | `auto first = xs.begin(); auto last = xs.end();` | |
| `x = next(it)`, caught `StopIteration` ends the loop | `first != last`, then `x = *first`, then `++first` | |
| `reversed(xs)` | `xs.rbegin()`, `xs.rend()` | Both walk backward without copying. |
| `3 in xs` | `std::find(b, e, 3) != e` | |
| `next((x for x in xs if x < 3), None)` | `std::find_if(b, e, [](int x) { return x < 3; })` | `None` there, `e` here, means "no match". |
| `range(5, 0, -1)` | `Countdown(5)` | Both count without storing their numbers. |
| a generator | an input iterator | Only one pass is guaranteed; a generator is gone once consumed. |

---

## Before you walk in

You should be able to answer each of these in one sentence:

1. What do `*it` and `it->` return on a `Chain<T>::iterator`, and why a reference rather than a copy?
2. Why may `end()` never be dereferenced, and what is true of `begin()` and `end()` for an empty container?
3. What would `begin() const` let a caller do if it returned an `iterator` instead of a `const_iterator`?
4. Name the four rungs of the category ladder in order, and the category that sits beside them.
5. What does `rbegin()`'s `*` read, given that it is built from `end()`?
6. In a template error from `std::sort`, where does the iterator category appear?

---

*These Field Notes are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
