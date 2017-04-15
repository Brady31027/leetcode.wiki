使用方法都差不多，等號左邊是一個 Interface (List)，右邊才是 new 出來真正的實作實體，有點像 factory pattern。
<pre>
List < String > arrayList= new ArrayList < String >();
List < String > linkedList = new LinkedList < String >();
</pre>

實作上，LinkedList 是一條 double-linked list，ArrayList 就是...痾...Array (VA 看起來連續的那種 array)

Performance 根據 [StackOverflow](http://stackoverflow.com/questions/322715/when-to-use-linkedlist-over-arraylist)


| Algorithm          | ArrayList | LinkedList | Note             |
|--------------------|:---------:|:----------:|:-----------------|
|seek front          | O(1)      | O(1)       |                  |
|seek back           | O(1)      | O(1)       |  next()          |
|seek to index       | O(1)      | O(N)       |  get(i)          |
|insert at front     | O(N)      | O(1)       |  add(0, v)       |
|insert at back      | O(1)      | O(1)       |  add(v) /* 若需要 array resize & copy，AL 總複雜度 O(N)*/ |
|insert after an item| O(N)      | O(1)       |  add(i, v) /* 找到 i 的complexity另計 */   |
          
§ ArrayLists are good for write-once-read-many or appenders,   
  but bad at add/remove from the front or middle.

結論:需要在 List 中間大量加入/刪除 element 時，用 LinkedList 較快，否則一般存取使用 ArrayList。
