# Data structures and algorithms in Python

A collection of coursework exercises and solution variants. Each script is independent. Files ending in `-sol.py` are kept separately for comparison.

## Try a circular queue

Run `python3 array-queue.py` with standard Python. The [queue](array-queue.py) has ten slots, but it reserves one so that equal head and tail indices always mean “empty”. The tenth insertion prints `Error: queue is full`. The two removals return 0 and 1, leaving 2 through 8 in order.

## Trace a graph by hand

In [dfs.py](dfs.py), both C and E lead to F. Starting at A visits **A B D E F C**. Starting at B reaches only **B D E F**. The visited list prevents a second visit to F.

Install Graphviz so that `dot` is on your PATH. In a Python virtual environment, run:

```sh
python -m pip install -r requirements.txt
python dfs.py
```

The script writes DOT, PDF and PNG versions of the graph in the working directory.

## Explore the exercises

| Topic | Files | What to look for |
| --- | --- | --- |
| Trees | [Basic](binary-tree.py) · [Extended](binary_tree_extended.py) · [Solution](binary-tree-sol.py) | Compare insertion and deletion across versions. |
| Linear structures | [Linked list](linked-list.py) · [Solution](linked-list-sol.py) | Follow the links as nodes change. |
| Priority queues | [Max heap](maxheap.py) | How the heap maintains the largest key at the root. |
| Graphs | [Dijkstra](dijkstra.py) · [Warshall](warshall-sol.py) | Shortest distances versus reachability. |
| Visualization | [Maze](maze.py) | How a path is represented in a grid. |
| Search | [Search exercise](search_solution.py) | Inspect the timing code and input sizes. |

Some files are unfinished classroom exercises. The quicksort file is empty. The runtime exercise contains serialized Python bytecode and is excluded from the walkthrough.
