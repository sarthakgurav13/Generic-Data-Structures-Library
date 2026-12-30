# Testing Plan

The supplied source currently has compile-time inconsistencies, so run these tests after correcting the node declarations and completing the generic type support.

## Common linked-list tests

1. Display an empty list.
2. Count an empty list.
3. Insert one element at the beginning and display it.
4. Insert one element at the end.
5. Insert at position 1, a middle position, and `count + 1`.
6. Delete the first element.
7. Delete the last element.
8. Delete a middle element.
9. Attempt insertion at position 0 and beyond `count + 1`.
10. Attempt deletion at position 0 and beyond `count`.
11. Delete all elements and verify the empty state.
12. Repeat tests with duplicate and negative values.

## Circular-list invariants

After every operation, verify:

- An empty list has both endpoint pointers set to null.
- A one-node circular list points back to itself.
- In a singly circular list, the tail's next link points to the head.
- In a doubly circular list, the tail's next link points to the head and the head's previous link points to the tail.
- Display terminates after exactly the number of nodes; it must not modify the stored head pointer.

## Stack tests

- Pop from an empty stack.
- Push one item, then pop it.
- Push multiple items and verify reverse insertion order on pop.
- Verify count after each operation.
- Test values of each supported template type once generic node storage is implemented.

## Queue tests

- Dequeue from an empty queue.
- Enqueue one item, then dequeue it.
- Enqueue multiple items and verify insertion order on dequeue.
- Verify count after each operation.
- Test repeated enqueue/dequeue cycles and return to empty.

## Source issues to resolve before testing

- Align node member declarations with the `next` and `prev` members used by methods.
- Change node payload fields from `int` to the template type `T` if the library is intended to be generic.
- Ensure `Snode` and `Dnode` have consistent, correct pointer fields.
- Avoid changing the head pointer inside `Display`; traverse using a temporary pointer.
- Review empty-structure and single-node cases in every operation.
- Replace sentinel return values such as `-1` with a documented error-handling strategy that works for generic types.
- Add a test driver; the current `main()` only returns success and does not exercise the structures.
