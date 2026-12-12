---
title: The Balanced Hall — Field Notes
permalink: /companion/floor-09h/
---

# Field Notes · The Balanced Hall

*Read with ODS §7.2 (rotations only: Figure 7.6, `rotateLeft`/`rotateRight`) and the AVL paragraphs of §9.4. These notes cover what the book doesn't.*

ODS never builds an AVL tree. It shows rotations in §7.2, in service of the treap, and
describes AVL trees in two paragraphs of §9.4. These notes fill the gap: measuring a lean,
why a rotation is safe, choosing one, and what a full AVL tree adds. They quote
`hero/BST.h` but never fill in the five helpers you write there.

---

## 1. The stick: sorted input and height n−1

A binary search tree is fast only when it is short: `find` goes down one level per
step, so a lookup can visit height + 1 nodes. Nothing in the insert rule keeps the height
small. The shape depends on the order the keys arrive in:

<!-- output: floor-09h/stick.out -->
```text
15 keys (1..15), four insertion orders

sorted  : 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15
    height 14, a find may look at up to 15 nodes
shuffled: 9 4 13 2 7 11 15 1 6 3 12 8 14 5 10
    height 4, a find may look at up to 5 nodes
reversed: 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1
    height 14, a find may look at up to 15 nodes
best    : 8 4 12 2 6 10 14 1 3 5 7 9 11 13 15
    height 3, a find may look at up to 4 nodes

shortest possible height for 15 nodes: 3
```

With sorted input, every new key is larger than everything already in the tree, so it
goes right at every node and lands below the previous key. The tree becomes a single
chain: n nodes, height n − 1. Reversed input builds the mirror-image chain, going left
every time. Both are correct search trees, and both search in `O(n)`, like a linked list.

The shuffled order comes close to the "best" order (middle key first, then the middles
of each half), which reaches the minimum of 3. Height near log₂ n is the goal. And sorted
input is common: data often comes out of another sorted structure.

---

## 2. `signedHeight`, and the balance factor

To measure a lean you compare the heights of a node's two subtrees. That needs a height
for an *empty* subtree, and the convention matters. Your Floor 9 `height()` counts edges
and returns 0 for both an empty tree and a single leaf. This week's starter adds a second
ruler:

<!-- starter: project/floor-09h-starter/hero/BST.h -->
```cpp
    // signedHeight — like heightFrom() but an EMPTY subtree is -1, not 0
    // (a leaf is 0, a missing child is -1). PROVIDED — this is the ruler
    // your balance factor measures with. See the header note.
    static int signedHeight(const Node* n) {
        if (n == nullptr) return -1;
        return 1 + std::max(signedHeight(n->left), signedHeight(n->right));
    }
```

On any non-empty tree the two rulers agree. They differ only at `nullptr`: `heightFrom`
says 0, `signedHeight` says −1. This is the same convention ODS uses: the `height(u)`
in ODS §6.1.1 also returns −1 for `nil`.

The **balance factor** of a node is the height of its left subtree minus the height of its
right subtree, using `signedHeight`. The delegator's comment states the sign:

<!-- starter: project/floor-09h-starter/hero/BST.h -->
```cpp
    // Balance factor of the root: signedHeight(left) - signedHeight(right).
    // 0 = level; positive = left-heavy; negative = right-heavy.
    int balanceFactor() const { return balanceFactorOf(root_); }
```

Left minus right, always. Some books subtract the other way round, so check the
convention before comparing answers with another source.

Here is why −1 matters. Insert 3, 2, 1 into an empty tree and you get a short left-leaning
chain: 3 at the top, 2 as its left child, 1 below that. At node 3 the left subtree (2 and
1) has height 1 and the right subtree is empty. With `signedHeight` the factor is
1 − (−1) = +2, which is out of balance. Measured with `heightFrom`, the empty side would be
0 and the factor would be 1 − 0 = 1, so the chain would look acceptable. The starter's
header note says it plainly:

<!-- starter: project/floor-09h-starter/hero/BST.h -->
```cpp
// Floor 9's height() counts EDGES, so an empty tree and a single leaf are
// both 0. Balance needs a finer ruler: an empty subtree must count as -1,
// one *less* than a leaf. That is the standard balance-factor convention,
// and it is the only reason a three-node stick reads as unbalanced instead
// of balanced. signedHeight() is provided for exactly that.
```

One more convention from the stub's comment: a null node's balance factor is 0. An empty
tree leans neither way.

---

## 3. The AVL invariant

A tree is **height-balanced**, the AVL property, when *every* node has a balance factor of
−1, 0 or +1. ODS §9.4 states it the same way: at each node, the heights of the left and
right subtrees differ by at most one.

<!-- starter: project/floor-09h-starter/hero/BST.h -->
```cpp
    // True iff EVERY node is height-balanced — no node's two subtrees differ
    // in height by more than 1. This is the AVL invariant. A bushy tree
    // passes; Floor 9's sorted-insert stick fails.
    bool isBalanced() const { return isBalancedFrom(root_); }
```

The word *every* is the trap. Checking only the root is not enough. Insert 4, 3, 2, 1, 5,
6, 7: the root 4 has a left chain 3, 2, 1 and a right chain 5, 6, 7. Both sides have height
2, so the root's factor is 2 − 2 = 0. Yet node 3 has a left subtree of height 1 and no right
child, a factor of +2. The root looks level while the tree under it leans. A correct check
has to visit every node.

Why is the rule worth enforcing? ODS §9.4 gives the payoff: an AVL tree with n nodes has
height at most about 1.44 log₂ n. Search, insert and remove all walk one root-to-leaf
path, so all three stay `O(log n)`.

<div class="callout lore" markdown="1">
<p class="callout-title">The Leaning Tower</p>

McCown's catalogue has a root balance factor of −3, and one bad node is enough to fail.
Passing is the hard direction: every node must clear the check.
</div>

---

## 4. Rotations keep the in-order walk

A **rotation** is a local change of shape. It takes a parent and one of its children and
swaps which of them is on top. ODS §7.2 introduces it with Figure 7.6; study that figure
first. Your starter draws the right rotation:

<!-- starter: project/floor-09h-starter/hero/BST.h -->
```cpp
    // Right rotation around n. n's LEFT child (pivot) becomes the new subtree
    // root; n becomes pivot's right child; pivot's old right subtree becomes
    // n's new left. Return the new subtree root. Precondition: n and n->left
    // are non-null. A rotation does NOT change the in-order order — that is
    // exactly what makes it a safe repair.
    //
    /*
               n                 pivot
              / \                /   \
          pivot  c    =>        a     n
           / \                        / \
          a   b                      b   c
    */
```

The names follow the direction of the move. A **right** rotation lifts the **left** child,
and the old parent moves down and to the right. A **left** rotation is the mirror: it lifts
the **right** child. ODS uses the same naming.

Why does the in-order walk survive? Read the five pieces left to right in the *before*
picture: everything in `a`, then `pivot`, then everything in `b`, then `n`, then everything
in `c`. Now read the *after* picture: `a`, `pivot`, `b`, `n`, `c`. Same sequence. The
only piece that changes parents is `b`. Every key in `b` is larger than `pivot` (it was
in pivot's right subtree) and smaller than `n` (it was in n's left subtree), so it belongs
between them, which is exactly where it lands. The subtrees move as whole units.

Here is a right rotation on a six-node tree, with the in-order walk printed before and
after:

<!-- output: floor-09h/inorder.out -->
```text
Drawn sideways: root at the left edge, right child above, left child below.

BEFORE: inserted 50 30 60 20 40 10

          60
    50
                40
          30
                20
                      10

  in-order: 10 20 30 40 50 60
  height:   3

AFTER: one right rotation at 50

                60
          50
                40
    30
          20
                10

  in-order: 10 20 30 40 50 60
  height:   2
```

In the picture's terms, `n` is 50, `pivot` is 30, `a` is the subtree {20, 10}, `b` is
{40} and `c` is {60}. Key 40 was 30's right child and becomes 50's left child: that is
the `b` move. The height drops from 3 to 2. The in-order walk does not change.

A rotation re-links a fixed number of pointers, so it costs `O(1)` no matter how big
`a`, `b` and `c` are. Floor 9 already showed you what a sorted in-order walk says about a
tree. Combine that with this section and you have the full argument that a rotation is safe.

### ODS's rotation versus yours

The two versions differ in how they reconnect the result to the rest of the tree. ODS §7.2
prints `void rotateLeft(Node *u)` and `rotateRight`. ODS nodes have **parent pointers**, so
its rotation does all the reconnecting itself. It finds `u`'s parent and points that
parent's child link at `w`, fixes the parent pointers of `w`, `u` and the middle subtree,
and updates the tree's root `r` when `u` was the root. It returns nothing.

Your nodes have no parent pointer, so a rotation can't reach the link that points at it.
Instead it **returns the new subtree root**, and the caller stores it:

<!-- starter: project/floor-09h-starter/hero/BST.h -->
```cpp
    bool rotateRootLeft() {
        if (root_ == nullptr || root_->right == nullptr) return false;
        root_ = rotateLeft(root_);
        return true;
    }
```

That is the same "return the new subtree, let the caller re-link it" pattern as your Floor
9 `insertInto` and `removeFrom`. Forget the assignment and `root_` still points at the old
root, which is now a child.

---

## 5. Choosing the single rotation

A node is out of balance when its factor reaches +2 or −2. The starter's comment on your
Friday stub gives the rule:

<!-- starter: project/floor-09h-starter/hero/BST.h -->
```cpp
    // If n is out of balance, apply the one rotation that fixes a simple
    // imbalance: rotate right if left-heavy, left if right-heavy. Return the
    // (possibly new) subtree root. A real AVL tree calls this at every node
    // on the way back up an insert/remove (and adds a second rotation for the
    // zig-zag cases); here we touch the single-rotation case at one node.
```

Section 4's example is this rule in action. Node 50 had a tall left side, and the right
rotation lifted 30 into its place.

Notice the word *simple* in that comment. A single rotation fixes a **straight-line**
lean, where the tall side's child leans the same way as the node does (left child of a
left-heavy node, also heavy on its left or level). It does **not** fix a zig-zag, which
is section 6.

It also does not cure a stick. Your `balanceRoot` rotates once, at the root. On the
15-node sorted stick that makes 2 the root, with 1 on its left and the chain 3, …, 15 on
its right: one level shorter, still nowhere near balanced, because every node down the
chain leans.

---

## 6. What a full AVL adds

ODS §9.4 summarises the real machine in one sentence. After an `add(x)` or `remove(x)`,
walk back up the path to the root and rebalance at each node whose subtrees differ in
height by two. Figure 9.10 there shows the result. A node whose subtrees have heights
h and h + 2 becomes a node whose subtrees both have height at most h + 1, using at most
two rotations. A full AVL implementation adds three things your floor leaves out:

- **Rebalancing on the way up.** An insert changes heights only along the path it walked
  down, so that path is the only place a factor can reach ±2. A recursive insert that
  returns the new subtree root (as yours does) can call the rebalance at each node as the
  recursion unwinds. Because it is done on every insert, the tree never gets the chance to
  become a stick.
- **Stored heights.** `signedHeight` recomputes a height by visiting the whole subtree,
  which is `O(n)`. A real AVL node stores its own height and updates it after each change
  and each rotation. That keeps each rebalance `O(1)` and each insert `O(log n)`.
- **The zig-zag cases.** Suppose a node is left-heavy, but its left child is heavier on its
  *right*, so the path to the deepest key goes left and then right. This is the
  **left-right** case. The keys that make the node too tall are in the middle subtree
  (`b` in section 4's picture), and a right rotation at the node only moves `b` across to
  the other side. One rotation at the top does not fix it. The full AVL first rotates
  **left at the child**, which turns the zig-zag into a straight line, then rotates
  **right at the node**. This is a **double rotation**. The **right-left** case is its
  mirror: a right rotation at the child, then a left rotation at the node. You can spot a
  zig-zag when the node's balance factor and its heavy child's balance factor have
  opposite signs.

All of this is short to describe and fiddly to get right, especially for removal.

---

## 7. Why you reach for `std::set` / `std::map`

The C++ standard requires `std::set` and `std::map` to insert, erase and find in `O(log n)`
time, and the common standard libraries (MSVC's, GCC's libstdc++ and Clang's libc++) all
meet that with a **red-black tree**. That is the structure in ODS §9.2: a different
balance rule from AVL, still kept with rotations. Its height bound is a little looser, at
most 2 log₂ n against AVL's 1.44 log₂ n, but it is still logarithmic.

The `benchmark balance` table on the floor page shows what that guarantee is worth on
sorted input. Your plain BST's height grows with N (999 at N = 1000), while `std::set`'s
`find` time barely moves.

So the professional default is to use the balanced container, not write one. The
library's version is far better tested than anything you will write this week, handles
removal, and gives you iterators that walk in sorted order. You write a rotation this week
to understand what the library does, so you can trust it. Floor 10 starts using it.

---

## Before you walk in

You should be able to answer each of these in one sentence:

1. What does `signedHeight` return for an empty subtree and for a leaf, and how does that differ from `height()`?
2. What does a balance factor of −1 tell you about a node, given the floor's sign convention?
3. Why is checking the root's balance factor not enough to decide whether a tree is AVL-balanced?
4. In a right rotation, which child moves up, and which subtree changes parents?
5. Why does your `rotateLeft` return a `Node*` when ODS's `rotateLeft` returns `void`?
6. How can you tell from balance factors that a lean is a zig-zag rather than a straight line?

---

*These Field Notes are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
