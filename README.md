# Generic Data Structures Library

A C++ learning project containing implementations of common linked-list-based data structures, a stack, and a queue.

## Data structures

| Data structure | Type | Main operations |
|---|---|---|
| Singly Linear Linked List | Linear, singly linked | Insert, delete, display, count |
| Doubly Linear Linked List | Linear, doubly linked | Insert, delete, display, count |
| Singly Circular Linked List | Circular, singly linked | Insert, delete, display, count |
| Doubly Circular Linked List | Circular, doubly linked | Insert, delete, display, count |
| Stack | LIFO | `push`, `pop`, display, count |
| Queue | FIFO | `enqueue`, `dequeue`, display, count |

## Repository layout

```text
Generic-Data-Structures-Library/
├── Implementation/
│   └── Generic_Data_Structures_Library.cpp
├── Documentation/
│   ├── Singly-Linear-Linked-List/
│   ├── Doubly-Linear-Linked-List/
│   ├── Singly-Circular-Linked-List/
│   ├── Doubly-Circular-Linked-List/
│   ├── Stack/
│   ├── Queue/
│   ├── ARCHITECTURE.md
│   ├── COMPLEXITY.md
│   └── TESTING.md
├── .gitignore
├── CONTRIBUTING.md
└── LICENSE
```

## Project status

**Documentation and source snapshot:** this repository packages the supplied source file without changing its implementation.

**Build status:** the uploaded snapshot needs code corrections before it can be compiled and used as a working library. In particular, the node structures declare members named `first`/`last`, while the implementation accesses `next`/`prev`; the node payload is declared as `int` even though the classes are templated on `T`. The singly linked list class is also named `SignlyLLL` in the supplied source. These are recorded as source-level issues rather than silently changed during documentation.

## Getting started

1. Clone the repository.
2. Open `Implementation/Generic_Data_Structures_Library.cpp` in a C++ IDE.
3. Review and resolve the source issues listed in the project status and `Documentation/TESTING.md`.
4. Add a driver program that creates each data structure, exercises its operations, and verifies its output.
5. Compile after the implementation is corrected. For a typical modern compiler, the eventual command can be:

```bash
g++ -std=c++17 -Wall -Wextra -pedantic Implementation/Generic_Data_Structures_Library.cpp -o data_structures
```

The command is a build target for the corrected source; it is not a claim that the supplied snapshot currently compiles.

## Documentation

- [Architecture](Documentation/ARCHITECTURE.md)
- [Complexity analysis](Documentation/COMPLEXITY.md)
- [Testing plan](Documentation/TESTING.md)
- [Singly Linear Linked List](Documentation/Singly-Linear-Linked-List/README.md)
- [Doubly Linear Linked List](Documentation/Doubly-Linear-Linked-List/README.md)
- [Singly Circular Linked List](Documentation/Singly-Circular-Linked-List/README.md)
- [Doubly Circular Linked List](Documentation/Doubly-Circular-Linked-List/README.md)
- [Stack](Documentation/Stack/README.md)
- [Queue](Documentation/Queue/README.md)

## Learning objectives

- Understand node-based memory representation.
- Compare singly linked and doubly linked structures.
- Understand linear and circular link relationships.
- Implement positional insertion and deletion.
- Apply LIFO and FIFO principles.
- Analyze time and auxiliary-space complexity.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Keep implementation changes and documentation changes synchronized.

## License

This project is provided under the MIT License. See [LICENSE](LICENSE).
