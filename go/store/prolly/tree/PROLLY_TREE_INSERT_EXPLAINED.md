# Prolly Tree Insert Path: Maintaining Ordering Consistency

This document provides an in-depth walkthrough of how Dolt's prolly tree maintains ordering consistency during insert operations. We'll trace through the complete code path with detailed explanations.

## Table of Contents

1. [Overview](#overview)
2. [Data Structures](#data-structures)
3. [The Insert Path](#the-insert-path)
4. [Detailed Code Walkthrough](#detailed-code-walkthrough)
5. [Ordering Invariants](#ordering-invariants)

---

## Overview

A **prolly tree** (probabilistic B-tree) is a content-addressed, ordered tree structure that provides:
- **Deterministic chunk boundaries**: Same data always produces the same tree structure
- **Structural sharing**: Unchanged subtrees are reused across versions
- **Efficient diffs**: Changes can be detected by comparing root hashes

### Key Insight: Ordering is Maintained at Multiple Levels

1. **Mutations are pre-sorted** before being applied (via skip list)
2. **Binary search** navigates to the correct position in the existing tree
3. **The chunker** rebuilds nodes while preserving key order
4. **The splitter** determines chunk boundaries based on key hashes (not position)

---

## Data Structures

### Node (`node.go:39-56`)

```go
type Node struct {
    // subtrees contains the key cardinality of each child tree (lazy-loaded)
    subtrees *subtreeCounts
    // keys and values cache offset metadata for fast Item lookups
    keys   *message.ItemAccess
    values *message.ItemAccess
    // msg is the underlying Flatbuffers-encoded data
    msg serial.Message
    // count is the number of key-value pairs
    count uint16
    // level is 0 for leaves, 1+ for internal nodes
    level uint16
}
```

**Key ordering property**: Within each node, keys are stored in sorted order at indices 0, 1, 2, ..., count-1.

### Cursor (`node_cursor.go:33-38`)

```go
type cursor struct {
    nrw    NodeStore    // Storage backend
    parent *cursor      // Parent cursor (linked list to root)
    nd     *Node        // Current node
    idx    int          // Current index within node
}
```

The cursor forms a **path from leaf to root**. This is crucial for maintaining consistency during tree traversal and modification.

### Chunker (`chunker.go:39-48`)

```go
type chunker[S message.Serializer] struct {
    splitter   nodeSplitter       // Decides where to split chunks
    serializer S                  // Serializes nodes to bytes
    ns         NodeStore          // Persistent storage
    cur        *cursor            // Tracks position in OLD tree
    parent     *chunker[S]        // Parent chunker (for internal nodes)
    builder    *nodeBuilder[S]    // Accumulates items for current chunk
    level      int                // Tree level (0 = leaf)
    done       bool               // Finalization flag
}
```

### MutableMap (`mutable_map.go:24-27`)

```go
type MutableMap[K, V ~[]byte, O Ordering[K], M MapInterface[K, V, O]] struct {
    Edits  *skip.List    // Pending edits in SORTED order
    Static M             // Underlying immutable tree
}
```

---

## The Insert Path

### High-Level Flow

```
User calls Put(key, value)
         │
         ▼
┌────────────────────────────┐
│ 1. Skip List captures edit │  ◄── Maintains sorted order via O(log n) insert
│    in sorted position      │
└────────────────────────────┘
         │
         ▼ (on Flush/Commit)
┌────────────────────────────┐
│ 2. MutationIter iterates   │  ◄── Yields edits in sorted order
│    edits in sorted order   │
└────────────────────────────┘
         │
         ▼
┌────────────────────────────┐
│ 3. ApplyMutations builds   │  ◄── Core algorithm
│    new tree                │
└────────────────────────────┘
         │
         ├──────────────────────┐
         ▼                      ▼
┌─────────────────┐    ┌─────────────────────┐
│ 4a. Cursor seeks│    │ 4b. Chunker advances│
│ to mutation key │    │ and applies edit    │
└─────────────────┘    └─────────────────────┘
         │                      │
         └──────────┬───────────┘
                    ▼
┌────────────────────────────┐
│ 5. Splitter determines     │  ◄── Content-based, deterministic boundaries
│    chunk boundaries        │
└────────────────────────────┘
         │
         ▼
┌────────────────────────────┐
│ 6. New nodes written,      │
│    root returned           │
└────────────────────────────┘
```

---

## Detailed Code Walkthrough

### Step 1: Collecting Mutations in Sorted Order

When a user inserts a key-value pair:

**`mutable_map.go:29-32`**
```go
func (m MutableMap[K, V, O, M]) Put(ctx context.Context, key K, value V) error {
    m.Edits.Put(ctx, key, value)  // Insert into skip list
    return nil
}
```

The skip list maintains sorted order. Here's how:

**`skip/list.go:157-191`**
```go
func (l *List) Put(ctx context.Context, key, val []byte) {
    // ... validation ...

    // CRITICAL: Find the path to the greatest existing key LESS than |key|
    // This maintains the sorted invariant
    var path tower
    next, prev := l.headTower(), sentinelId
    for h := maxHeight; h >= 0; {
        curr := l.nodePtr(next[h])
        // Descend if current key >= our key (can't advance further at this level)
        if l.compareKeys(ctx, key, curr.key) <= 0 {
            path[h] = prev
            h--
            continue
        }
        // Advance at this level (current key < our key)
        next = &curr.next
        prev = curr.id
    }

    // Check if key already exists
    node := l.nodePtr(path[0])
    node = l.nodePtr(node.next[0])

    if l.compareKeys(ctx, key, node.key) == 0 {
        l.overwrite(key, val, &path, node)  // Update existing
    } else {
        l.insert(key, val, &path)           // Insert new
        l.count++
    }
}
```

**Key insight**: The skip list uses binary search (via multi-level pointers) to find the correct sorted position in O(log n) time.

### Step 2: Iterating Mutations in Sorted Order

When it's time to apply mutations:

**`mutable_map.go:99-101`**
```go
func (m MutableMap[K, V, O, M]) Mutations() MutationIter {
    return orderedListIter[K, V]{iter: m.Edits.IterAtStart()}
}
```

**`mutable_map.go:109-116`**
```go
func (it orderedListIter[K, V]) NextMutation(context.Context) (mutation Mutation) {
    mutation.Key, mutation.Value = it.iter.Current()
    if mutation.Key == nil {
        return mutation  // End of iteration
    }
    it.iter.Advance()  // Move to next (sorted) entry
    return mutation
}
```

### Step 3: ApplyMutations - The Core Algorithm

**`mutator.go:63-152`**
```go
func ApplyMutations[K ~[]byte, O Ordering[K], S message.Serializer](
    ctx context.Context,
    ns NodeStore,
    root *Node,
    order O,
    serializer S,
    edits MutationIter,
) (*Node, error) {
    // Get first mutation
    newMutation := edits.NextMutation(ctx)
    newKey := newMutation.Key
    newValue := newMutation.Value
    if newKey == nil {
        return root, nil // No mutations to apply
    }

    // STEP 3a: Create cursor at first mutation's position in OLD tree
    // This uses binary search to find where the key belongs
    cur, err := newCursorAtKey(ctx, ns, root, K(newKey), order)
    if err != nil {
        return nil, err
    }

    // STEP 3b: Create chunker with a CLONE of the cursor
    // The chunker tracks where we are in building the NEW tree
    // The clone is needed because cur and chkr.cur can diverge
    chkr, err := newChunker(ctx, cur.clone(), 0, ns, serializer)
    if err != nil {
        return nil, err
    }

    // STEP 3c: Process each mutation in sorted order
    for newKey != nil {
        // Move cursor to this mutation's position
        err = Seek(ctx, cur, K(newKey), order)
        if err != nil {
            return nil, err
        }

        // Check if key already exists at cursor position
        var oldValue Item
        if cur.Valid() {
            if order.Compare(ctx, K(newKey), K(cur.CurrentKey())) == 0 {
                oldValue = cur.currentValue()
            }

            // Skip no-op mutations (same key AND same value)
            if equalValues(newValue, oldValue) && bytes.Equal(newKey, cur.CurrentKey()) {
                // ... skip to next mutation ...
                continue
            }
        }

        // Skip deletes of non-existent keys
        if oldValue == nil && newValue == nil {
            // ... skip to next mutation ...
            continue
        }

        // STEP 3d: Advance chunker to catch up with cursor
        // This copies unchanged items from old tree to new tree
        err = chkr.advanceTo(ctx, cur)
        if err != nil {
            return nil, err
        }

        // STEP 3e: Apply the mutation
        if oldValue == nil {
            err = chkr.AddPair(ctx, newKey, newValue)      // INSERT
        } else {
            if newValue != nil {
                err = chkr.UpdatePair(ctx, newKey, newValue)  // UPDATE
            } else {
                err = chkr.DeletePair(ctx, newKey, oldValue)  // DELETE
            }
        }
        if err != nil {
            return nil, err
        }

        // Get next mutation and VERIFY SORTED ORDER
        prev := newKey
        newMutation = edits.NextMutation(ctx)
        newKey = newMutation.Key
        newValue = newMutation.Value
        if newKey != nil {
            // CRITICAL ASSERTION: Mutations MUST be sorted!
            assertTrue(order.Compare(ctx, K(newKey), K(prev)) > 0,
                "expected sorted edits: %v, %v", prev, newKey)
        }
    }

    // Finalize and return new root
    return chkr.Done(ctx)
}
```

### Step 4a: Binary Search to Find Position

**`node_cursor.go:220-245`**
```go
// searchForKey returns a SearchFn for |key|.
// This function implements binary search on a node's keys.
func searchForKey[K ~[]byte, O Ordering[K]](key K, order O) SearchFn {
    return func(ctx context.Context, nd *Node) (idx int) {
        // Handle flattened leaf nodes (1 value, 0 keys)
        if nd.keys.IsEmpty() {
            return 0
        }

        n := int(nd.Count())
        // Define f(-1) == false and f(n) == true.
        // Invariant: f(i-1) == false, f(j) == true.
        //
        // We're looking for the smallest i where key <= node.key[i]
        i, j := 0, n
        for i < j {
            h := int(uint(i+j) >> 1) // Overflow-safe midpoint
            less := order.Compare(ctx, key, K(nd.GetKey(h))) <= 0
            if !less {
                i = h + 1 // key > node.key[h], search right half
            } else {
                j = h     // key <= node.key[h], search left half
            }
        }
        // i == j is the insertion point
        // If key exists, it's at index i
        // If key doesn't exist, i is where it would be inserted
        return i
    }
}
```

**Creating cursor at a key (`node_cursor.go:165-184`):**
```go
func newCursorFromSearchFn(ctx context.Context, ns NodeStore, nd *Node, search SearchFn) (cur *cursor, err error) {
    cur = &cursor{nd: nd, nrw: ns}

    // Binary search at root level
    cur.idx = search(ctx, cur.nd)

    // Descend through internal nodes to leaf
    for !cur.isLeaf() {
        // Keep index in bounds for internal nodes
        cur.keepInBounds()

        // Fetch child node at current index
        nd, err = fetchChild(ctx, ns, cur.currentRef())
        if err != nil {
            return cur, err
        }

        // Create child cursor, linking to parent
        parent := cur
        cur = &cursor{nd: nd, parent: parent, nrw: ns}

        // Binary search within this level
        cur.idx = search(ctx, cur.nd)
    }
    return
}
```

**Key insight**: The cursor forms a **linked list from leaf to root**, where each level's index represents the path taken through the tree. This is essential for efficient navigation and modification.

### Step 4b: Chunker Advances and Applies Edits

The chunker must "catch up" to where the cursor is before applying an edit:

**`chunker.go:147-256`**
```go
// advanceTo progresses the chunker until its tracking cursor catches up with
// |next|, a cursor indicating next key where an edit will be applied.
func (tc *chunker[S]) advanceTo(ctx context.Context, next *cursor) error {
    // Compare chunker's cursor position to mutation cursor position
    cmp := tc.cur.compare(next)

    if cmp == 0 { // step (1)
        // Already at the right position
        return nil
    } else if cmp > 0 {
        // Edge case: chunker is ahead (due to seek bug workaround)
        // Advance next cursor to catch up
        for tc.cur.compare(next) > 0 {
            if err := next.advance(ctx); err != nil {
                return err
            }
        }
        return nil
    }

    // cmp < 0: chunker is behind, need to copy items from old tree

    // Get current subtree size (for internal nodes)
    sz, err := tc.cur.currentSubtreeSize()
    if err != nil {
        return err
    }

    // Append current item to new tree, check if it crossed a chunk boundary
    split, err := tc.append(ctx, tc.cur.CurrentKey(), tc.cur.currentValue(), sz)
    if err != nil {
        return err
    }

    // step (2): Keep copying items until we catch up OR synchronize
    for !(split && tc.cur.atNodeEnd()) {
        // Move to next item in old tree
        err = tc.cur.advance(ctx)
        if err != nil {
            return err
        }

        // Check if we've caught up
        if cmp = tc.cur.compare(next); cmp >= 0 {
            return nil
        }

        // Copy this item to new tree
        sz, err := tc.cur.currentSubtreeSize()
        if err != nil {
            return err
        }
        split, err = tc.append(ctx, tc.cur.CurrentKey(), tc.cur.currentValue(), sz)
        if err != nil {
            return err
        }
    }

    // step (3): Check if we've synchronized at a chunk boundary
    if tc.cur.parent == nil || next.parent == nil {
        // At root level, just copy cursor position
        tc.cur.copy(next)
        return nil
    }

    if tc.cur.parent.compare(next.parent) == 0 {
        // Parent cursors aligned - we're synchronized
        tc.cur.copy(next)
        return nil
    }

    // step (4): Need to recurse into parent levels
    // We've hit a chunk boundary but parents aren't aligned

    // Advance parent cursor since we wrote a complete chunk
    err = tc.cur.parent.advance(ctx)
    if err != nil {
        return err
    }
    tc.cur.invalidateAtEnd()

    // Recursively align parent chunkers
    err = tc.parent.advanceTo(ctx, next.parent)
    if err != nil {
        return err
    }

    // Fast forward to edit position
    tc.cur.copy(next)

    // Re-process prefix of current chunk
    // (because we may have skipped items that belong in this chunk)
    err = tc.processPrefix(ctx)
    if err != nil {
        return err
    }
    return nil
}
```

**Adding a new pair (`chunker.go:128-131`):**
```go
func (tc *chunker[S]) AddPair(ctx context.Context, key, value Item) error {
    // Simply append with subtree count of 1 (leaf item)
    _, err := tc.append(ctx, Item(key), Item(value), 1)
    return err
}
```

**Updating a pair (`chunker.go:134-140`):**
```go
func (tc *chunker[S]) UpdatePair(ctx context.Context, key, value Item) error {
    // Skip the OLD key-value pair
    if err := tc.skip(ctx); err != nil {
        return err
    }
    // Append the NEW key-value pair in its place
    _, err := tc.append(ctx, Item(key), Item(value), 1)
    return err
}
```

**Deleting a pair (`chunker.go:143-145`):**
```go
func (tc *chunker[S]) DeletePair(ctx context.Context, _, _ Item) error {
    // Just skip over the old pair (don't copy it to new tree)
    return tc.skip(ctx)
}
```

### Step 5: The Append Operation and Chunk Boundary Detection

**`chunker.go:318-369`**
```go
// append adds a new key-value pair to the chunker, enforcing critical invariants
func (tc *chunker[S]) append(ctx context.Context, key, value Item, subtree uint64) (bool, error) {
    // INVARIANT 1: Key-value pairs stay together in same node
    // INVARIANT 2: Total node size cannot exceed MaxVectorOffset (uint16 max)
    // INVARIANT 3: Internal nodes must have >= 2 pairs (prevents infinite recursion)

    // Check for degenerate case (internal node with only 1 pair)
    degenerate := !tc.isLeaf() && tc.builder.count() == 1

    // Check if this pair would overflow the node
    overflow := !tc.builder.hasCapacity(key, value)

    if overflow && degenerate {
        // Invariants 2 and 3 conflict - impossible situation
        panic("impossible node")
    }

    if overflow {
        // Enforce invariants 1 and 2:
        // Current pair won't fit, force a boundary HERE
        // The pair goes in the NEXT chunk
        err := tc.handleChunkBoundary(ctx)
        if err != nil {
            return false, err
        }
    }

    // Add items to the builder (maintains key order)
    tc.builder.addItems(key, value, subtree)

    // Feed key-value to splitter for boundary detection
    err := tc.splitter.Append(key, value)
    if err != nil {
        return false, err
    }

    // Recompute degenerate check with new item count
    degenerate = !tc.isLeaf() && tc.builder.count() == 1

    // Check if splitter says we crossed a boundary
    // BUT don't split if it would create a degenerate node
    if tc.splitter.CrossedBoundary() && !degenerate {
        err := tc.handleChunkBoundary(ctx)
        if err != nil {
            return false, err
        }
        return true, nil  // Boundary was crossed
    }

    return false, nil  // No boundary crossed
}
```

**Handling chunk boundaries (`chunker.go:381-396`):**
```go
func (tc *chunker[S]) handleChunkBoundary(ctx context.Context) error {
    assertTrue(tc.builder.count() > 0, "in-progress chunk must be non-empty")

    // Build the node from accumulated items
    novel, err := writeNewNode(ctx, tc.ns, tc.builder)
    if err != nil {
        return err
    }

    // Pass this node reference up to parent chunker
    // This is how internal nodes get built
    if _, err = tc.appendToParent(ctx, novel); err != nil {
        return err
    }

    // Reset splitter for next chunk
    tc.splitter.Reset()

    return nil
}
```

### Step 6: The Splitter - Deterministic Chunk Boundaries

The splitter determines WHERE chunk boundaries occur. This is **content-addressed**: the same keys always produce the same boundaries.

**`node_splitter.go:174-213`**
```go
type keySplitter struct {
    count, size     uint32
    crossedBoundary bool
    salt uint64     // Level-specific to prevent collisions
}

func (ks *keySplitter) Append(key, value Item) error {
    thisSize := uint32(len(key) + len(value))
    ks.size += thisSize

    // Minimum chunk size: 512 bytes
    if ks.size < minChunkSize {
        return nil
    }

    // Maximum chunk size: 16KB (force split)
    if ks.size > maxChunkSize {
        ks.crossedBoundary = true
        return nil
    }

    // Hash the KEY (not value) - this is why same keys = same structure
    h := xxHash32(key, ks.salt)

    // Use Weibull distribution to determine split probability
    ks.crossedBoundary = weibullCheck(ks.size, thisSize, h)
    return nil
}
```

**The Weibull check - probabilistic but deterministic (`node_splitter.go:244-258`):**
```go
// weibullCheck returns true if we should split at |hash| for a record
// inserted into a chunk of size |size|.
//
// The logic: Given that we haven't split on previous records up to
// |size - thisSize|, what's the probability we should split NOW?
// This is (CDF(end) - CDF(start)) / (1 - CDF(start))
//
// As chunk size grows, it becomes easier to split, creating a
// Weibull-like distribution instead of geometric.
func weibullCheck(size, thisSize, hash uint32) bool {
    startx := float64(size - thisSize)
    start := -math.Expm1(-math.Pow(startx/L, K))  // CDF at start

    endx := float64(size)
    end := -math.Expm1(-math.Pow(endx/L, K))      // CDF at end

    p := float64(hash) / maxUint32  // Normalize hash to [0,1)
    d := 1 - start
    if d <= 0 {
        return true
    }
    target := (end - start) / d  // Conditional probability
    return p < target            // Split if hash falls in target range
}
```

**Key insight**: The hash is computed from the **key**, not the position. This means:
- Same keys → Same hash → Same split decisions → Same tree structure
- Different keys at same position → Different hash → Potentially different structure

---

## Ordering Invariants

### Invariant 1: Mutations are Applied in Sorted Order

**Enforced at**: `mutator.go:147`
```go
assertTrue(order.Compare(ctx, K(newKey), K(prev)) > 0,
    "expected sorted edits: %v, %v", prev, newKey)
```

### Invariant 2: Keys Within a Node are Sorted

**Maintained by**:
- Binary search finds correct position (`node_cursor.go:220-245`)
- Chunker processes items in order (`chunker.go:advanceTo`)
- Builder appends in order (`node_builder.go:86-96`)

### Invariant 3: Internal Node Keys are Upper Bounds

Each internal node's key[i] is the **maximum key** in the subtree at child[i].

**Maintained by**: `node_builder.go:33-62`
```go
func writeNewNode[S message.Serializer](...) (novelNode, error) {
    // ...
    var lastKey Item
    if node.Count() > 0 {
        k := getLastKey(node)  // Gets the MAXIMUM key
        lastKey = ns.Pool().Get(uint64(len(k)))
        copy(lastKey, k)
    }

    return novelNode{
        // ...
        lastKey:   lastKey,  // This becomes the parent's key
        // ...
    }, nil
}
```

### Invariant 4: Chunk Boundaries are Content-Determined

**Maintained by**: The splitter only looks at key content, not position:
```go
h := xxHash32(key, ks.salt)  // Only the KEY determines the hash
```

---

## Visual Example

Consider inserting key "D" into this tree:

**Before:**
```
        [Root: E, K]
       /     |      \
    [B,C]  [F,G,H]  [L,M]
```

**Step 1**: Skip list receives Put("D", value)
- Skip list inserts "D" in sorted position: [B, C, D, F, G, H, ...]

**Step 2**: ApplyMutations iterates to "D"

**Step 3**: Cursor seeks to "D"
- Binary search at root: "D" < "E" → go left
- Binary search in [B,C]: "D" > "C" → idx=2 (past end, but valid insert point)

**Step 4**: Chunker advances
- Copies B, C to new builder
- Arrives at position for D

**Step 5**: AddPair("D", value)
- Appends D to builder: [B, C, D]
- Splitter hashes "D" → doesn't cross boundary

**Step 6**: Finalize
- Continue processing remaining keys
- Build new nodes, potentially with different boundaries

**After:**
```
        [Root: D, K]        (or different structure depending on hash)
       /     |      \
    [B,C]  [D,F,G,H] [L,M]

    OR

        [Root: C, H, K]
       /    |    |    \
    [B,C] [D,F] [G,H] [L,M]
```

The exact structure depends on the hash of "D" and whether it triggers a boundary, but **ordering is always preserved**.

---

## Summary

Prolly trees maintain ordering consistency through a multi-layered approach:

1. **Pre-sorting**: Mutations collected in a skip list, yielded in sorted order
2. **Binary search**: Cursors navigate to exact positions using O(log n) search
3. **In-order processing**: Chunker copies old items and inserts new items in key order
4. **Content-addressed splitting**: Same keys always produce same boundaries
5. **Hierarchical construction**: Parent nodes receive child references in order

This design enables:
- Efficient O(log n) lookups
- O(k log n) insertions for k mutations
- Structural sharing for unchanged subtrees
- Deterministic tree structure for identical data
