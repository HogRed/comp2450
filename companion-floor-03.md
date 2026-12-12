---
title: The Forgemaster's Vault — Field Notes
permalink: /companion/floor-03/
---

# Field Notes · The Forgemaster's Vault

*This is the reading for Floor 3. ODS doesn't teach templates or exceptions.*

ODS writes its code for any element type `T`, but never explains how C++ makes that work,
and it doesn't teach exceptions. So these notes are the whole reading. They use small
examples of their own (a `largest` function, a `Box` class, a `LockedVault` exception) and
never show the bodies you write in `Search.h`, `Bag.h` or `BagException.h`.

---

## 1. Function templates

A **function template** is a function with a type left blank. You write the body once, with
a placeholder type `T`, and the compiler fills the blank in for each type you call it with:

<!-- example: floor-03/largest.cpp -->
```cpp
#include <iostream>
#include <string>
#include <vector>

// One source body. The compiler stamps a fresh copy for each T it is used with.
// Pre: values is not empty. T must support < and copying.
template <typename T>
T largest(const std::vector<T>& values) {
    T best = values[0];
    for (const T& v : values) {
        if (best < v) {
            best = v;
        }
    }
    return best;
}

int main() {
    std::vector<int> damage = {12, 40, 7, 33};
    std::vector<std::string> runes = {"ember", "frost", "ash", "gale"};

    std::cout << "largest damage: " << largest(damage) << "\n";      // T deduced as int
    std::cout << "largest rune:   " << largest(runes) << "\n";       // T deduced as std::string
    std::cout << "explicit T:     " << largest<int>({5, 9, 2}) << "\n";  // T named by hand
    return 0;
}
```

<!-- output: floor-03/largest.out -->
```text
largest damage: 40
largest rune:   gale
explicit T:     9
```

Four things to take from this:

- **`template <typename T>`** announces the placeholder. `typename` and `class` mean the
  same thing in that spot; the floor's starters use `typename`.
- **Deduction.** In `largest(damage)` the argument is a `std::vector<int>`, so the compiler
  works out `T = int`. For `std::string`, `<` compares character by character,
  so `"gale"` wins. A braced list like `{5, 9, 2}` has no type to deduce from, so
  the third call names `T` by hand: `largest<int>`.
- **Stamping.** Each distinct `T` gets its own compiled copy of the function, called an
  **instantiation**. This program has two: `largest<int>` and `largest<std::string>`. The
  third call reuses `largest<int>`, because the compiler stamps each `T` once.
- **The body sets the rules for `T`.** Nothing in the template's first line says "`T` must
  support `<`". The requirement comes from the body: `best < v` needs a `<`, and
  `T best = values[0]` needs a copy. A `Pre:` comment writes those rules down for humans,
  as the starter does for `findByName`:

<!-- starter: project/floor-03-starter/bestiary/Search.h -->
```cpp
// Big-O:    O(n). Linear scan, same as Floor 1's linearSearch.
// Returns:  pointer into the container at the first match, or nullptr.
// Pre:      T must have a data member `name` comparable to std::string.
```

One more rule, and it isn't optional. A template's body must sit in a header, not a `.cpp`:

<!-- starter: project/floor-03-starter/bestiary/Search.h -->
```cpp
// Notice that findByName<T>'s body lives in THIS header. Template bodies
// must be visible to every caller so the compiler can stamp the right
// version for each T. A .cpp file would only build it for the types it
// happened to name inside itself — useless. Function templates in .h.
// That's a language rule, not a style choice.
```

---

## 2. Reading a template compiler error

Call `largest` on a type that has no `<` and the program won't compile. Here a `Rune` is a
plain struct with no comparison defined:

<!-- example: floor-03/largest-err.cpp -->
```cpp
// expect: compile-error
#include <string>
#include <vector>

template <typename T>
T largest(const std::vector<T>& values) {
    T best = values[0];
    for (const T& v : values) {
        if (best < v) {
            best = v;
        }
    }
    return best;
}

struct Rune {
    std::string name;
    int power;
};

int main() {
    std::vector<Rune> runes = { {"ember", 3}, {"frost", 5} };
    Rune top = largest(runes);
    return top.power;
}
```

The first line is a marker for our build script; line 9 is `if (best < v)` and line 23 is
`Rune top = largest(runes);`. This is what Visual Studio's compiler prints. In the Output
window each line starts with the file's full path, which is cut here:

<!-- output: floor-03/largest-err.err -->
```text
largest-err.cpp(9): error C2676: binary '<': 'T' does not define this operator or a conversion to a type acceptable to the predefined operator
        with
        [
            T=Rune
        ]
largest-err.cpp(9): note: the template instantiation context (the oldest one first) is
largest-err.cpp(23): note: see reference to function template instantiation 'T largest<Rune>(const std::vector<Rune,std::allocator<Rune>> &)' being compiled
...
```

Read it in three passes.

1. **Find the one line that names the real problem.** It's the line with `error` and a code
   (`C2676`). Ignore the long tail for now and read the message: *binary `<`: `T` does not
   define this operator*. The `with [ T=Rune ]` block underneath fills in the blank, so the
   whole sentence is "`Rune` has no `<`."
2. **Notice where it points.** The compiler blames line 9, *inside the template*, because
   that's where the `<` failed. But line 9 is correct. It works for every `T` that has a
   `<`.
3. **Trace back to your line.** Below the error is the *template instantiation context*: a
   list of `see reference to ... being compiled` lines, one for each step that led to this
   stamping. Scan them for a line in your own code, outside the template. Here there is
   one: line 23, the call that asked for `largest<Rune>`. That is the line you got wrong.
   The fix belongs there, or in `Rune`, which could be given a `<`. The template isn't
   broken.

In your project the shape is the same, just spread across files: the error names a line in
a header such as `Search.h`, and the context names a line in `main.cpp`. When there are
several errors, read the first one first; later errors are often knock-on effects of it.
Copy the whole message from the **Output** window. The Error List shows only the one-line
summary, without the context lines that lead back to your code.

**An empty vector wouldn't help.** Change line 22 to `std::vector<Rune> runes;` and the
error is identical, even though the loop could never run. Stamping happens at compile time,
and the compiler checks the whole stamped body for that `T`. It doesn't know, or care,
what values will be in the vector at run time.

---

## 3. Class templates and stamping

A **class template** leaves a type blank in a whole class. `Box` below holds one value of
any type:

<!-- example: floor-03/box.cpp -->
```cpp
#include <iostream>
#include <string>

// A class template is a mold, not a class. Box<int> and Box<std::string>
// are two separate classes that the compiler stamps from it.
template <typename T>
class Box {
public:
    explicit Box(const T& v) : value_(v) { ++made; }
    const T& get() const { return value_; }
    void put(const T& v) { value_ = v; }

    static inline int made = 0;  // one counter PER stamped class

private:
    T value_;
};

int main() {
    Box<int> gold(50);
    Box<int> silver(12);
    Box<std::string> scroll(std::string("map of the vault"));

    gold.put(gold.get() + silver.get());
    std::cout << "gold:   " << gold.get() << "\n";
    std::cout << "scroll: " << scroll.get() << "\n";
    std::cout << "Box<int> objects made:         " << Box<int>::made << "\n";
    std::cout << "Box<std::string> objects made: " << Box<std::string>::made << "\n";
    return 0;
}
```

<!-- output: floor-03/box.out -->
```text
gold:   62
scroll: map of the vault
Box<int> objects made:         2
Box<std::string> objects made: 1
```

`Box` on its own is not a type; you can't declare a variable of type `Box`. `Box<int>` is a
type, and so is `Box<std::string>`. The compiler stamps each the first time the program
needs it: `Box<int>` at the line declaring `gold`, `Box<std::string>` at the line declaring
`scroll`. The `made` counter proves they are separate classes. A `static` member belongs to
the class, not to any one object, and each stamped class has its own: two `Box<int>`
objects, one `Box<std::string>`. (`static inline`, from C++17, lets it be initialised
inside the class.)

Two details matter for `Bag<T>`:

- **Member functions are stamped only when used.** This program never calls `put` on a
  `Box<std::string>`, so that member function is never stamped. Declaring a `Bag<int>` is
  fine for the same reason; an error appears only when some code needs a body that `int`
  can't satisfy.
- **`typename` before a dependent type.** Inside the template, `std::vector<T>::iterator`
  depends on `T`, and until `T` is known the compiler can't tell whether that name is a type
  or a value. `typename` tells it "this is a type":

<!-- starter: project/floor-03-starter/hero/Bag.h -->
```cpp
    using iterator       = typename std::vector<T>::iterator;
    using const_iterator = typename std::vector<T>::const_iterator;
```

On Wednesday the inventory's declaration in `Hero.h` changes to `Bag<Item>`, and the
bestiary becomes a `Bag<Monster>`. Where your code names each type is where that stamping
is requested. Because `Bag<T>` will supply `begin()` and `end()` with `const`
versions, a range-based `for` works on a `const Bag<T>&` just as it does on a
`const std::vector<T>&`. That's why the starter says `findByName`'s body won't change
when its parameter does.

<div class="callout lore" markdown="1">
<p class="callout-title">One mold, many castings</p>

The Forgemaster never carves a second mold. Every `Bag` in the keep is pressed from the
same one; the brass only changes when you name a new metal in the angle brackets.
</div>

---

## 4. Exceptions: `throw`, `catch`, `what()`

A function that returns a gold count has no sensible number to return when the door is
sealed. An **exception** lets it report the problem to a caller that *can* deal with it:

<!-- example: floor-03/vault.cpp -->
```cpp
#include <exception>
#include <iostream>
#include <string>

// A custom exception. Inheriting from std::exception is what lets a
// catch (const std::exception&) handler catch it and call what().
class LockedVault : public std::exception {
public:
    const char* what() const noexcept override {
        return "the vault is sealed and you have no key";
    }
};

// Deep in the game. This function can't fix a sealed door, so it reports.
int openVault(bool hasKey) {
    std::cout << "  turning the handle...\n";
    if (!hasKey) {
        throw LockedVault();
    }
    std::cout << "  the door swings open\n";
    return 100;
}

// One level up. The command handler CAN do something: tell the player.
void tryDoor(const std::string& door, bool hasKey) {
    std::cout << door << ":\n";
    try {
        int gold = openVault(hasKey);
        std::cout << "  found " << gold << " gold\n";
    } catch (const std::exception& e) {
        std::cout << "  cannot open: " << e.what() << "\n";
    }
    std::cout << "  back at the prompt\n";
}

int main() {
    tryDoor("east door", true);
    tryDoor("iron door", false);
    return 0;
}
```

<!-- output: floor-03/vault.out -->
```text
east door:
  turning the handle...
  the door swings open
  found 100 gold
  back at the prompt
iron door:
  turning the handle...
  cannot open: the vault is sealed and you have no key
  back at the prompt
```

Follow the iron door. `throw LockedVault();` builds an exception object and leaves
`openVault` immediately, so "the door swings open" never prints and nothing is returned.
Control drops out of the `try` block too, so "found ... gold" is skipped. It lands in the
first `catch` whose type matches, runs it, and carries on after it: "back at the prompt".
Leaving functions this way, one after another, is called **unwinding the stack**.

The `catch` asks for `const std::exception&` and still catches a `LockedVault`, because a
`LockedVault` *is a* `std::exception`. That base class is the reason to inherit from it:
any handler written for `std::exception` will catch your type too. Always catch **by
`const` reference**. Catching `std::exception` by value copies only the base part, and
`e.what()` would then return a generic library message instead of yours.

`what()` has to match the base class's signature. It returns a `const char*`, is `const`, and
is `noexcept`: it promises never to throw. `override` asks the compiler to check that you
really are overriding the base version. `BagException` has the same shape:

<!-- starter: project/floor-03-starter/hero/BagException.h -->
```cpp
class BagException : public std::exception {
```

<!-- starter: project/floor-03-starter/hero/BagException.h -->
```cpp
    // Override the std::exception "what's wrong" virtual. MUST be
    // noexcept to match the base class contract — a what() that throws
    // inside a catch block is a particularly cursed kind of bug.
    const char* what() const noexcept override {
        // TODO Floor 3 (Fri): return msg_.c_str(). One line.
        //
        // c_str() hands out a pointer into msg_'s internal storage. The
        // pointer stays valid as long as the BagException (and thus its
        // msg_ member) lives — typically until the catch block ends.
        return "TODO: BagException::what() not yet implemented (Floor 3 Fri)";
    }
```

`LockedVault` can return a string literal, because a literal lives for the whole program.
`BagException`'s message contains numbers known only at run time, so it has to be built and
stored in a member, and `what()` hands out a pointer into that member. Never return
`c_str()` of a *local* `std::string`; the string is destroyed when `what()` returns and the
pointer dangles.

**What if nobody catches it?** Suppose `tryDoor` had no `try` and no `catch`, and nothing
above it did either. The `LockedVault` would leave `tryDoor`, then `main`. An exception
that escapes `main` makes the runtime call `std::terminate`, which by default aborts the
program: neither "cannot open" nor "back at the prompt" prints. In a Visual Studio Debug
build you'll typically see a dialog reporting that `abort()` has been called. That is a
crash, not an error message.

---

## 5. `operator[]` vs `at()`, and where to catch

`std::vector` offers two ways to read element `i`. `[]` doesn't check `i`. `at(i)` checks
it and throws `std::out_of_range` when `i >= size()`:

<!-- example: floor-03/checked.cpp -->
```cpp
#include <iostream>
#include <stdexcept>
#include <vector>

int main() {
    std::vector<int> chest = {10, 20, 30};

    std::cout << "chest[1]    = " << chest[1] << "\n";     // in range: fine
    std::cout << "chest.at(1) = " << chest.at(1) << "\n";  // in range: same answer

    try {
        std::cout << chest.at(7) << "\n";  // out of range: at() checks and throws
    } catch (const std::out_of_range& e) {
        std::cout << "at(7) threw std::out_of_range: " << e.what() << "\n";
    }
    // chest[7] would compile too, but reading it is undefined behaviour.
    // Nothing checks; nothing throws. So it is not run here.
    return 0;
}
```

<!-- output: floor-03/checked.out -->
```text
chest[1]    = 20
chest.at(1) = 20
at(7) threw std::out_of_range: invalid vector subscript
```

The text of `what()` here is Microsoft's; other compilers word it differently. The type,
`std::out_of_range`, is guaranteed everywhere. `chest[7]` is **undefined behaviour**: the
program may print garbage, crash, or appear to work, and one run that "worked" proves
nothing about the next. The check costs one comparison per call, and the starter says when
each one fits:

<!-- starter: project/floor-03-starter/hero/Bag.h -->
```cpp
    // operator[] does NOT bounds-check. It is the fast path. Callers
    // who KNOW their index is in range use this — for instance, the
    // body of a `for (size_t i = 0; i < bag.size(); ++i)` loop can't
    // possibly be out of range. When the index came from USER INPUT,
    // prefer at() (below).
```

Your `Bag<T>` follows the same split, except its `at()` throws a `BagException`.

**Where to catch.** Catch at the level that can actually *do* something about the problem.
In `vault.cpp` that's `tryDoor`, which can tell the player and move on; `openVault` can't.
In the game it's the main command loop, which can print the message and show the prompt
again. A small helper in the middle usually can't, so it lets the exception pass through.

A `catch (...)` catches exceptions of *every* type. With a real body, kept to a narrow
`try`, it can be fine. `main.cpp` already has one around a single conversion, and it tells
the player what went wrong:

<!-- starter: project/floor-03-starter/main.cpp -->
```cpp
            try { n = std::stoull(rest); }
            catch (...) {
                std::cout << "Usage: inspect <n>\n";
                continue;
            }
```

**Why `catch (...) { }` is worse than no catch at all.** With no catch, a failure is loud:
the program stops, and you know something went wrong. An empty catch-all swallows every
exception, including ones you never anticipated, and execution carries on as if the command
had succeeded. The command does nothing, half-finished work stays half-finished, and there
is no message to debug from. It would even hide the starter's safety net: each unwritten
`Bag` method throws a `std::logic_error` naming itself. A crash tells you there is a bug.
The empty handler hides it and leaves a program that is quietly wrong.

---

## If you're coming from Python

| Python | C++ this week | Notes |
|---|---|---|
| `def largest(values):` with no type hints | `template <typename T> T largest(const std::vector<T>& values)` | Both work for any type that supports the operations used. Python finds a missing `<` at run time, when that line runs; C++ checks each stamping at compile time. |
| `class LockedVault(Exception):` with `def __str__(self):` | `class LockedVault : public std::exception` with `what()` | `str(e)` in Python, `e.what()` in C++. |
| `raise LockedVault()` | `throw LockedVault();` | |
| `try:` ... `except LockedVault as e:` | `try { ... } catch (const LockedVault& e) { ... }` | Catch by `const` reference in C++. |
| `except Exception as e:` | `catch (const std::exception& e)` | Catches the base class and everything derived from it. |
| `except: pass` | `catch (...) { }` | The same trap in both languages. |
| `items[99]` raises `IndexError` | `v.at(99)` throws `std::out_of_range` | Python's `[]` always checks. C++'s `v[99]` doesn't check at all; it's undefined behaviour. |
| an uncaught exception prints a traceback and exits | an uncaught exception calls `std::terminate` | No traceback in C++; the program just aborts. |

---

## Before you walk in

You should be able to answer each of these in one sentence:

1. In `largest(damage)`, how does the compiler know what `T` is?
2. Why must a template's body live in a header rather than a `.cpp` file?
3. In a template compiler error, which line names the real problem, and how do you find the line in your own code that caused it?
4. Why do `Box<int>` and `Box<std::string>` each have their own `made` counter?
5. Why does a `catch (const std::exception& e)` handler catch a `LockedVault`?
6. What happens when an exception escapes `main`?

---

*These Field Notes are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
