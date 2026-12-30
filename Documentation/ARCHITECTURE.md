# Architecture

## Overview

The supplied source is organized into six data-structure classes. The linked-list classes use node-based storage, while Stack and Queue use singly linked node chains.

## Node concepts

- **Singly linked node:** stores a value and one link to the next node.
- **Doubly linked node:** stores a value and links to both the next and previous nodes.

The uploaded source currently declares node members inconsistently with the member names used by its methods. The intended relationships below describe the data-structure design, not a verified build of the current source.

## Linear and circular lists

- A linear singly linked list ends when the final node's `next` link is null.
- A linear doubly linked list has forward and backward links; the first node has no predecessor and the last node has no successor.
- A circular singly linked list links the last node back to the first node.
- A circular doubly linked list links the last node to the first node and the first node back to the last node.

## Stack and Queue

- Stack follows **LIFO** (Last In, First Out). `push` adds an item and `pop` removes the most recently added item.
- Queue follows **FIFO** (First In, First Out). `enqueue` adds an item at the rear and `dequeue` removes an item from the front.

## Generic programming note

The classes use template parameters, but the supplied node payload fields are declared as `int`. To support arbitrary `T` values, the node payload type must also be `T`, and all operations must consistently use that type.
