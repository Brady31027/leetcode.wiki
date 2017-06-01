### Introduction
Deques are a generalization of stacks and queues. Deques support thread-safe, memory efficient appends and pops from either side of the deque with approximately the same O(1) performance in either direction. Though list objects support similar operations, they are optimized for fast fixed-length operations and incur O(n) memory movement costs for pop(0) and insert(0, v) operations which change both the size and position of the underlying data representation.

If maxlen is not specified or is None, deques may grow to an arbitrary length. Otherwise, the deque is bounded to the specified maximum length. Once a bounded length deque is full, when new items are added, a corresponding number of items are discarded from the opposite end.

### Functions
* append(x)
  * Add x to the right side of the deque.
* appendleft(x)
  * Add x to the left side of the deque.
* clear()
  * Remove all elements from the deque leaving it with length 0.
* count(x)
  * Count the number of deque elements equal to x.
* extend(iterable)
  * Extend the right side of the deque by appending elements from the iterable argument.
* extendleft(iterable)
  * Extend the left side of the deque by appending elements from iterable. 
  * The series of left appends results in **reversing** the order of elements in the iterable argument.
* pop()
  * Remove and return an element from the right side of the deque. 
  * If no elements are present, raises an IndexError.
* popleft()
  * Remove and return an element from the left side of the deque. 
  * If no elements are present, raises an IndexError.
* remove(value)
  * Removed the first occurrence of value. 
  * If not found, raises a ValueError.
* reverse()
  * Reverse the elements of the deque in-place and then return None.
* rotate(n)
  * Rotate the deque n steps to the right. 
  * If n is negative, rotate to the left. 
  * Rotating one step to the right is equivalent to: d.appendleft(d.pop()).
  
### Read-only Attribute  
* maxlen
  * Maximum size of a deque or None if unbounded.

### Performance Hints
* Indexed access is O(1) at both ends but slows to O(n) in the middle. 
* For fast random access, use lists instead.