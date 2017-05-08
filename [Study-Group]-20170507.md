#### Attendee
POC, MJ, and Brady
***
  
#### Presentation
**Brady**
* No.136 Single Number
* No.137 Single Number II
* No.190 Reverse Bits
  * ```python
      # Entry solution
      def reverseBits(self, n):
          ans = 0
          for sft in range(0, 32):
              val = (n >> sft) & 0x1
              ans = ( ans << 1 ) | val
          return ans
    ```
* No.191 Number of 1 Bits
* No.201 Bitwise AND of Numbers Range
  * Consider the the starting and ending point -> seems not gonna work because it's ADD, not XOR
* No.231 Power of Two
* No.260 Single Number III
* No.268 Missing Number 
* No.318 Maximum Product of Word Lengths
* No.342 Power of Four

(Following questions will be presented next week)  
No.371 Sum of Two Integers  
No.389 Find the Difference  
No.393 UTF-8 Validation  
No.401 Binary Watch  
No.461 Hamming Distance  
No.462 Minimum Moves to Equal Array Elements II  
No.477 Total Hamming Distance  
  
**MJ**
* Tree
  * Tree to Array
    * Complete binary tree -> p(n), lc(2n), rc(2n+1)
    * Try to traverse tree in-orderly, pre-orderly, and post-orderly via iteration
  * N-ary tree

**POC**

* Design Pattern -- Strategy
* Algorithm -- Quick Sort

