### Introduction  
  
This module implements heap queue a.k.a. priority queue. Heap is a binary tree in which all parents' value are **less or equal to** their children.
* For a zero based heap, heap[k] <= heap[2*k+1] (left child) and heap[k] <= heap[2*k+2] (right child)
* Because it's a sorted binary tree, the minimal value is must the root heap[0]
  
### Functions
  
* heapq.heapify(list)
  * Transform list into a heap, in-place, in linear time  
* heapq.heappush(heap, item)
  * Push the value item onto the heap, maintaining the heap invariant
* heapq.heappop(heap)
  * Pop and return the smallest item from the heap, maintaining the heap invariant
  * To access the smallest item without popping it, use heap[0]
  * If the heap is empty, IndexError is raised
* heapq.heappushpop(heap, item)
  * Push item to the heap, then pop and return the smallest item from the heap
  * The combined action runs more efficiently than heappush() followed by a separate call to heappop()
* heapq.heapreplace(heap, item)
  * Pop and return the smallest item from the heap, and also push the new item
  * The heap size doesn’t change. If the heap is empty, IndexError is raised  
* <pre>
    headq.heappushpop() is equal to push() and then pop()
    heapq.heapreplace() is equal to pop and then push()
    * heappushpop() will never meet IndexError
    * heappushpop() is possible to push() and pop() the same item
  </pre>
* heapq.merge(*iterables)
  * Merge multiple **sorted** (smallest to largest) inputs into a single **sorted** (smallest to largest) output
    * E.g. merge timestamped entries from multiple log files. Returns an iterator over the sorted values
  * Similar to sorted() but returns an iterator, does not pull the data into memory all at once
* heapq.nlargest(n, iterable[, key])
  * Return a **list** with the n largest elements from the dataset defined by iterable
  * The **key** option specifies a function of one argument that is used to extract a comparison key from each item
  * key=str.lower equivalent to: sorted(iterable, key=key, reverse=True)[:n]
* heapq.nsmallest(n, iterable[, key])
  * Return a list with the n smallest elements from the dataset defined by iterable. 
  * key specifies a function of one argument that is used to extract a comparison key from each item
  * key=str.lower Equivalent to: sorted(iterable, key=key)[:n]
* Performance hint
* <pre>
    heapq.nlargest() and heapq.nsmallest() perform best for smaller values of n !!
    For larger values, it is more efficient to use the sorted() function !!
    Also, when n==1, it is more efficient to use the built-in min() and max() functions !!
    If repeated usage of these functions is required, consider turning the iterable into an actual heap !!
  </pre>