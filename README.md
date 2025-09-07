# 🚀 100 Days of Data Structures & Algorithms

> A comprehensive journey through fundamental computer science concepts with practical implementations in Java

[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)]()
[![DSA](https://img.shields.io/badge/DSA-Learning-blue?style=for-the-badge)]()
[![Progress](https://img.shields.io/badge/Progress-9%2F100-green?style=for-the-badge)]()

## 📋 Table of Contents

- [🎯 Challenge Overview](#-challenge-overview)
- [📚 Learning Path](#-learning-path)
- [🏗️ Repository Structure](#️-repository-structure)
- [🔍 Quick Navigation](#-quick-navigation)
- [📈 Progress Tracker](#-progress-tracker)
- [🛠️ How to Use](#️-how-to-use)
- [🤝 Contributing](#-contributing)
- [📖 Resources](#-resources)

## 🎯 Challenge Overview

This repository documents my 100-day journey mastering Data Structures and Algorithms. Each day focuses on implementing, understanding, and optimizing fundamental CS concepts through practical Java implementations.

### Goals:
- ✅ Master fundamental data structures
- ✅ Implement essential algorithms
- ✅ Build comprehensive implementations from scratch
- ✅ Create a personal reference library
- ✅ Track learning progress and improvements

## 📚 Learning Path

### Phase 1: Foundations (Days 1-40)
- Arrays and Strings
- Linked Lists Operations
- Stacks and Queues
- Basic Searching & Sorting Algorithms

### Phase 2: Intermediate (Days 41-75)
- Trees and Binary Search Trees
- Heaps and Priority Queues
- Hash Tables and Maps
- Dynamic Programming Fundamentals

### Phase 3: Advanced (Days 76-100)
- Graphs and Graph Algorithms
- Advanced Dynamic Programming
- Greedy Algorithms
- Complex Algorithm Optimizations

## 🏗️ Repository Structure

```
100daysofDSA/
├── 📁 src/
│   ├── 📁 data-structures/     # Core data structure implementations
│   │   ├── arrays/             # Array operations and algorithms
│   │   ├── linked-lists/       # Various linked list implementations
│   │   ├── stacks/             # Stack operations and applications
│   │   ├── queues/             # Queue implementations
│   │   ├── trees/              # Binary trees, BST, AVL, etc.
│   │   ├── graphs/             # Graph representations and basic ops
│   │   ├── heaps/              # Min/Max heap implementations
│   │   ├── hash-tables/        # Hash table implementations
│   │   └── strings/            # String manipulation algorithms
│   ├── 📁 algorithms/          # Algorithm implementations
│   │   ├── sorting/            # All sorting algorithms
│   │   ├── searching/          # Various search techniques
│   │   ├── dynamic-programming/ # DP problems and solutions
│   │   ├── greedy/             # Greedy algorithm implementations
│   │   ├── backtracking/       # Backtracking solutions
│   │   ├── divide-conquer/     # Divide and conquer algorithms
│   │   ├── graph-algorithms/   # BFS, DFS, shortest path, etc.
│   │   └── string-algorithms/  # Pattern matching, etc.
│   └── 📁 utils/              # Helper utilities and common code
├── 📁 docs/                   # Documentation and guides
├── 📁 tests/                  # Unit tests and test cases
└── 📄 README.md
```

## 🔍 Quick Navigation

### 📊 Data Structures
| Structure | Implementation | Key Operations | Time Complexity | Status |
|-----------|---------------|----------------|-----------------|---------|
| [Arrays](src/data-structures/arrays/) | ✅ | Access, Insert, Delete | O(1), O(n), O(n) | ✅ |
| [Linked Lists](src/data-structures/linked-lists/) | ✅ | Insert, Delete, Search, Merge | O(1), O(1), O(n), O(n) | ✅ |
| [Stacks](src/data-structures/stacks/) | ✅ | Push, Pop, Peek, Validation | O(1), O(1), O(1), O(n) | ✅ |
| [Queues](src/data-structures/queues/) | 🔄 | Enqueue, Dequeue | O(1), O(1) | 🔄 |
| [Trees](src/data-structures/trees/) | ✅ | Insert, Search, Traversal | O(log n) avg | ✅ |
| [Strings](src/data-structures/strings/) | ✅ | Anagram, Palindrome | O(n), O(n) | ✅ |
| [Hash Tables](src/data-structures/hash-tables/) | ⏳ | Insert, Search, Delete | O(1) avg | ⏳ |
| [Heaps](src/data-structures/heaps/) | ⏳ | Insert, Extract | O(log n) | ⏳ |
| [Graphs](src/data-structures/graphs/) | ⏳ | BFS, DFS | O(V + E) | ⏳ |

### 🔄 Algorithms
| Category | Implementations | Status | Key Examples |
|----------|----------------|--------|--------------|
| **Searching** | Binary Search, Linear Search | ✅ | `BinarySearch.java` |
| **Dynamic Programming** | Climbing Stairs, Stock Trading | ✅ | `ClimbingStairs.java`, `BestTimeToBuySellStock.java` |
| **Sorting** | Bubble, Selection, Merge, Quick | 🔄 | Coming Soon |
| **Graph Algorithms** | BFS, DFS, Dijkstra | ⏳ | Planned |
| **String Algorithms** | Pattern Matching, KMP | 🔄 | In Development |
| **Greedy** | Activity Selection, Huffman | ⏳ | Planned |

**Legend:** ✅ Complete | 🔄 In Progress | ⏳ Planned

## 📈 Progress Tracker

### Current Implementations
- **Data Structures:** 6/9 categories started
- **Algorithms:** 2/8 categories implemented
- **Total Java Files:** 9 implementations
- **Lines of Code:** 500+ lines

### Recent Completions
- ✅ **Binary Search Algorithm** - Efficient searching in sorted arrays
- ✅ **Linked List Operations** - Complete CRUD operations with additional utilities
- ✅ **Tree Operations** - Binary tree traversals and manipulations
- ✅ **Stack Applications** - Parentheses validation and more
- ✅ **String Algorithms** - Anagram detection and palindrome checking
- ✅ **Dynamic Programming** - Fibonacci-style problems and optimization

### Current Focus Areas
- 🔄 **Queue Implementations** - Circular queues and priority queues
- 🔄 **Advanced Tree Operations** - AVL trees and tree balancing
- 🔄 **Sorting Algorithms** - Implementing all major sorting techniques

[📊 View Detailed Progress](docs/progress-tracker.md)

## 🛠️ How to Use

### Prerequisites
- Java 8+ installed
- Basic understanding of programming concepts
- IDE or text editor of choice

### Running the Code
```bash
# Clone the repository
git clone https://github.com/yourusername/100daysofDSA.git

# Navigate to project directory
cd 100daysofDSA

# Compile and run specific implementations
javac src/data-structures/linked-lists/LinkedListOpr.java
java src.datastructures.linkedlists.LinkedListOpr

# Run tree operations
javac src/data-structures/trees/TreeOpr.java
java src.datastructures.trees.TreeOpr
```

### Code Structure
Each implementation includes:
- 📝 **Clear Implementation:** Well-commented Java code
- 💡 **Algorithm Logic:** Step-by-step approach explanation
- ⚡ **Optimized Solutions:** Efficient implementations
- 🧪 **Built-in Testing:** Main methods with test cases
- 📊 **Complexity Notes:** Time and space analysis in comments

### Featured Implementations

#### 🔗 **Linked Lists** (`src/data-structures/linked-lists/`)
- **LinkedListOpr.java**: Complete linked list operations including cycle detection, middle node finding, reversal
- **Merge2LinkedList.java**: Merging two sorted linked lists efficiently

#### 🌳 **Trees** (`src/data-structures/trees/`)
- **TreeOpr.java**: Comprehensive binary tree operations including traversals, height calculation, diameter, and tree comparisons

#### 📚 **Stacks** (`src/data-structures/stacks/`)
- **ValidParenthesis.java**: Parentheses validation using stack data structure

#### 🔍 **Algorithms** (`src/algorithms/`)
- **BinarySearch.java**: Classic binary search implementation
- **ClimbingStairs.java**: Dynamic programming solution to staircase problem
- **BestTimeToBuySellStock.java**: Optimal stock trading algorithm

## 🤝 Contributing

While this is a personal learning journey, contributions are welcome!

### How to Contribute:
1. 🍴 Fork the repository
2. 🌿 Create a feature branch (`git checkout -b feature/new-algorithm`)
3. ✍️ Commit your changes (`git commit -m 'Add new algorithm implementation'`)
4. 📤 Push to the branch (`git push origin feature/new-algorithm`)
5. 🔄 Open a Pull Request

### Contribution Guidelines:
- Maintain existing code style and structure
- Include comprehensive comments and documentation
- Preserve original file content when restructuring
- Add test cases in main methods
- Update progress tracker if adding new implementations

## 📖 Resources

### 📚 Essential Books
- "Introduction to Algorithms" by CLRS
- "Data Structures and Algorithms in Java" by Robert Lafore
- "Algorithms, Part I & II" by Robert Sedgewick

### 🌐 Online Learning
- [GeeksforGeeks](https://www.geeksforgeeks.org/) - Comprehensive tutorials
- [Visualgo](https://visualgo.net/) - Algorithm visualizations
- [Java Documentation](https://docs.oracle.com/javase/) - Official Java reference

### 📺 Recommended Channels
- Abdul Bari - Algorithm explanations
- mycodeschool - Data structure fundamentals
- Tushar Roy - Coding interview preparation

---

## 📞 Connect

Feel free to reach out for discussions, suggestions, or collaboration!

- 📧 **Email:** your.email@example.com
- 💼 **LinkedIn:** [Your LinkedIn Profile]
- 🐦 **Twitter:** [@yourusername]

---

<div align="center">
<strong>⭐ Star this repository if you find it helpful! ⭐</strong>

<br><br>

**"Code is like humor. When you have to explain it, it's bad."** - Cory House
<br>
*Keep coding, keep learning!* 🚀

</div>