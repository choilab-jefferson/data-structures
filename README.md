# data-structures

## Data Structures with Python

Dynamic arrays, linked lists, stacks, circular queues, sets/maps, trees, heaps, tries, and graphs.

> **Copyright & Open License:** All text, Python code, exercises, and generated figures in this repository are **newly authored original works** prepared for open public release. No third-party textbook text, publisher figures, vendor lab manuals, or student records are included.
> - Code: **MIT License** · Narrative & diagrams: **CC BY 4.0**
> - Web Lecture Notes: [https://qradiomics.com/courses/data-structures/#lecture-notes](https://qradiomics.com/courses/data-structures/#lecture-notes)
> - *Historical curriculum reference: VSU CSCI 287 (Fall 2019, Fall 2020)*


### Module 1 — Linear & Associative Structures

| Chapter | What you learn |
|---|---|
| [Arrays & Dynamic Lists](Chapter01_Arrays_and_Dynamic_Lists.ipynb) | Contiguous memory, doubling resize, amortized $O(1)$ |
| [Doubly Linked Lists](Chapter02_Linked_Lists.ipynb) | Prev/next pointers, $O(1)$ head/tail ops |
| [Stacks & Circular Queues](Chapter03_Stacks_and_Queues.ipynb) | RPN postfix evaluator, modulo ring buffer |
| [Sets, Maps & Frequency Tables](Chapter04_Sets_and_Maps.ipynb) | `Counter`, hash lookup, $O(n)$ Two-Sum |

### Module 2 — Trees & Priority Structures

| Chapter | What you learn |
|---|---|
| [Binary Trees & Traversals](Chapter05_Trees_and_Traversals.ipynb) | Pre/in/post-order DFS, level-order BFS, height |
| [Binary Heaps & Heapsort](Chapter06_Heaps_and_Priority_Queues.ipynb) | Array-backed min-heap sift-up/down, heapsort |

### Module 3 — Prefix Trees & Graphs

| Chapter | What you learn |
|---|---|
| [Tries (Prefix Trees)](Chapter07_Tries.ipynb) | $O(L)$ word search & prefix autocomplete |
| [Graph Representations](Chapter08_Graph_Representations.ipynb) | Adjacency list vs. adjacency matrix |

## Running the notebooks

**Google Colab is the primary target.** Click any badge below to open and run directly in your browser with no local setup.

| Chapter | |
|---|---|
| Module 1: Arrays & Dynamic Lists | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/data-structures/blob/main/Chapter01_Arrays_and_Dynamic_Lists.ipynb) |
| Module 1: Doubly Linked Lists | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/data-structures/blob/main/Chapter02_Linked_Lists.ipynb) |
| Module 1: Stacks & Circular Queues | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/data-structures/blob/main/Chapter03_Stacks_and_Queues.ipynb) |
| Module 1: Sets, Maps & Frequency Tables | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/data-structures/blob/main/Chapter04_Sets_and_Maps.ipynb) |
| Module 2: Binary Trees & Traversals | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/data-structures/blob/main/Chapter05_Trees_and_Traversals.ipynb) |
| Module 2: Binary Heaps & Heapsort | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/data-structures/blob/main/Chapter06_Heaps_and_Priority_Queues.ipynb) |
| Module 3: Tries (Prefix Trees) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/data-structures/blob/main/Chapter07_Tries.ipynb) |
| Module 3: Graph Representations | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/data-structures/blob/main/Chapter08_Graph_Representations.ipynb) |

Local execution:

```bash
git clone https://github.com/choilab-jefferson/data-structures.git
cd data-structures
pip install -r requirements.txt
jupyter lab
```
