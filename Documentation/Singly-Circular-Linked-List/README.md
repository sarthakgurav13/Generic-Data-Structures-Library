# Singly Circular Linked List

A singly linked list in which the final node is intended to link back to the first node.

## Operations

| Operation | Description | Expected time |
|---|---|---:|
| `InsertFirst(T value)` | Adds a node at the beginning and maintains the circular link. | O(1) |
| `InsertLast(T value)` | Adds a node at the end using the tail pointer. | O(1) |
| `DeleteFirst()` | Removes the first node and repairs the circular link. | O(1) |
| `DeleteLast()` | Removes the final node. | O(n) |
| `InsertAtPos(T value, int position)` | Inserts at a 1-based position. | O(n) |
| `DeleteAtPos(int position)` | Removes the node at a 1-based position. | O(n) |
| `Display()` | Traverses one full cycle. | O(n) |
| `Count()` | Returns the stored element count. | O(1) |

## Position convention

The positional operations are documented as **1-based**: position `1` refers to the first node. Insertion at `count + 1` appends to the end; deletion accepts positions from `1` through `count`.

## Important implementation note

This document describes the intended data structure and the operations present in the uploaded source. The current source snapshot has node-member and template-type inconsistencies that must be fixed before it can compile and be tested. See [Testing Plan](../TESTING.md) and [Architecture](../ARCHITECTURE.md).
