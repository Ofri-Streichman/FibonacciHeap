# Fibonacci heap in Java

A course project from Data Structures at Tel Aviv University, built with Bar Jacob. Grade: 100.

## What it does
A full Fibonacci heap: a priority queue whose cheap operations make it the standard choice for algorithms like Dijkstra's shortest paths.

| Operation | Cost |
|---|---|
| `insert`, `findMin`, `meld` | O(1) |
| `decreaseKey` | O(1) amortized, using **cascading cuts** |
| `deleteMin`, `delete` | O(log n) amortized, with **consolidation** of trees by rank |

It also includes:
- **`kMin(H, k)`**: returns the k smallest keys of a heap that is a single binomial tree, in O(k · deg(H)), using a second heap of candidate nodes.
- **Instrumentation for analysis**: the heap's potential, and running counts of links and cuts, used to measure the amortized costs in practice.

## Files
| File | What's in it |
|---|---|
| `FibonacciHeap-main/FibonacciHeap/src/FibonacciHeap.java` | The heap and its nodes |
| `FibonacciHeap-main/FibonacciHeap/src/Heap.java`, `Test.java` | Supporting code and tests |
