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
  * ```python
      # Optimal solution
        def reverseBits(self, n):
          MSK_16_F = 0b11111111111111110000000000000000
          MSK_16_B = 0b00000000000000001111111111111111
          MSK_08_F = 0b11111111000000001111111100000000
          MSK_08_B = 0b00000000111111110000000011111111
          MSK_04_F = 0b11110000111100001111000011110000
          MSK_04_B = 0b00001111000011110000111100001111
          MSK_02_F = 0b11001100110011001100110011001100
          MSK_02_B = 0b00110011001100110011001100110011
          MSK_01_F = 0b10101010101010101010101010101010
          MSK_01_B = 0b01010101010101010101010101010101
          n = ( n & MSK_16_F ) >> 16 | ( n & MSK_16_B ) << 16
          n = ( n & MSK_08_F ) >> 8  | ( n & MSK_08_B ) << 8
          n = ( n & MSK_04_F ) >> 4  | ( n & MSK_04_B ) << 4
          n = ( n & MSK_02_F ) >> 2  | ( n & MSK_02_B ) << 2
          n = ( n & MSK_01_F ) >> 1  | ( n & MSK_01_B ) << 1
          return n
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

