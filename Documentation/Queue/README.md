# Queue

A linked-list-based FIFO (First In, First Out) structure.

## Operations

| Operation | Description | Expected time |
|---|---|---:|
| `enqueue(T value)` | Adds an element at the rear. The supplied implementation traverses from the head. | O(n) |
| `dequeue()` | Removes and returns the front element. | O(1) |
| `Display()` | Displays elements from front to rear. | O(n) |
| `Count()` | Returns the number of stored elements. | O(1) |

## Position convention

The positional operations are documented as **1-based**: position `1` refers to the first node. Insertion at `count + 1` appends to the end; deletion accepts positions from `1` through `count`.

## Important implementation note

This document describes the intended data structure and the operations present in the uploaded source. The current source snapshot has node-member and template-type inconsistencies that must be fixed before it can compile and be tested. See [Testing Plan](../TESTING.md) and [Architecture](../ARCHITECTURE.md).
