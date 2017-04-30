binary indexed tree (BIT) 基本是 array。   
用途是計算數列區間的和，限制是不可對數列做加點或減點 (數列長度不可變)，但點得值可以改變。  

探討 BIT 之前要先了解一些 bit manipulation 的手法  
* getLowestOne()
* ```python
    x = 5 # 0b101
    y = getLowestOne(x) # y = 1 (0b001)

    x = 4 # 0b100
    y = getLowestOne(x) # y = 4 (0b100)
  ```
  * Implementation
  * ```python
       lowestOne = x & (-x)
    ```
* getNumberAfterRemovingLowestOne()
* ```python
   x = 5 # 0b101
   y = getNumberAfterRemovingLowestOne(x) # y = 4 (0b100)

   x = 4 # 0b100
   y = getNumberAfterRemovingLowestOne(x) # y = 0 (0b000)
  ```
  * Implementation
  * ```python
     numberAfterRemovingLowestOne = x & (x - 1 )
     # which is equal to x - getLowestOne(x)
    ```

