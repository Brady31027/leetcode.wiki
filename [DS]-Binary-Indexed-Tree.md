binary indexed tree (BIT) 基本是 array。    
  
用途是計算數列區間的和，限制是不可對數列做加點或減點 (數列長度不可變)，但點得值可以改變。  
  
探討 BIT 之前要先了解一些 bit manipulation 的手法  

***  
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
***
BIT 起手式是透過大小不一長度為 2 based 的子序列來分割原始序列  
  
下圖 x 軸表示 x 值， y 軸表示 getLowestOne(x) 的值，這兩個維度可以組成一顆 BIT  

![bit](https://www.hrwhisper.me/wp-content/uploads/2015/11/fenwick_tree_binary_index_tree.jpg)  

幾個節點特性：
* 若節點 x 為 left child，則 parent 為 x + getLowestBit(x)
* 若節點 x 為 right child，則 parent 為 x - getLowestBit(x)

應用：
* 算 sum
  * 往左走，直到 starting point of the sum range
  * E.g. sumRange(1, 6) = element[1] + element[2] + ... + element[6]
    * sumRange(1, 6) = segment(1, 4) + segment(5, 6)
      * segment(1, 4) = element[1] + element[2] + ... + element[4]
      * segment(5, 6) = element[5] + element[6]
      * 重申一次，為什麼把 sumRange(1, 6) 拆成 sumRange(1, 4) 和 sumRange(5, 6)?
        * 因為 segment 長度為 2 based，透過 getLowestOne() & getNumberAfterRemovingLowestOne() 拆解
* Update element 的值
  * 往右走，將沿途的所有 element 做相對應的修改
  * E.g. element[2] = element[2] + 1
