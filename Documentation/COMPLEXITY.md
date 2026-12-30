# Complexity Analysis

The table describes the expected costs of the operations based on the algorithms represented in the supplied source. It is an algorithmic reference, not a benchmark of a compiling implementation.

| Structure | Operation | Time complexity | Reason |
|---|---|---:|---|
| Singly Linear Linked List | InsertFirst | O(1) | Update the head link |
| Singly Linear Linked List | InsertLast | O(n) | Traverse to the final node |
| Singly Linear Linked List | DeleteFirst | O(1) | Move the head |
| Singly Linear Linked List | DeleteLast | O(n) | Find the predecessor of the final node |
| Singly Linear Linked List | InsertAtPos | O(n) | Traverse to the insertion position |
| Singly Linear Linked List | DeleteAtPos | O(n) | Traverse to the target predecessor |
| Doubly Linear Linked List | InsertFirst | O(1) | Update head and adjacent links |
| Doubly Linear Linked List | InsertLast | O(1) | Maintain a tail pointer |
| Doubly Linear Linked List | DeleteFirst | O(1) | Update head and predecessor link |
| Doubly Linear Linked List | DeleteLast | O(1) | Use the tail's previous link |
| Doubly Linear Linked List | InsertAtPos / DeleteAtPos | O(n) | Traverse to the position |
| Singly Circular Linked List | InsertFirst | O(1) | Update head and circular tail link |
| Singly Circular Linked List | InsertLast | O(1) | Maintain head and tail pointers |
| Singly Circular Linked List | DeleteFirst | O(1) | Update head and tail link |
| Singly Circular Linked List | DeleteLast | O(n) | Find the node before the tail |
| Singly Circular Linked List | InsertAtPos / DeleteAtPos | O(n) | Traverse to the position |
| Doubly Circular Linked List | InsertFirst / InsertLast | O(1) | Maintain head, tail, and circular links |
| Doubly Circular Linked List | DeleteFirst / DeleteLast | O(1) | Update endpoint links |
| Doubly Circular Linked List | InsertAtPos / DeleteAtPos | O(n) | Traverse to the position |
| Stack | push / pop | O(1) | Operate at the head |
| Queue | enqueue | O(n) | The supplied algorithm traverses to the tail |
| Queue | dequeue | O(1) | Remove the head |

## Space complexity

For all six structures, storing `n` elements requires **O(n)** space. A linked node also requires memory for its data and one or more pointer fields. The exact overhead depends on the platform, compiler, alignment, and node definition.
