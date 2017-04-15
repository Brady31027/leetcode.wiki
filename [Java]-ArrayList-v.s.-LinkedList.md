
[StackOverflow](http://stackoverflow.com/questions/322715/when-to-use-linkedlist-over-arraylist)

| Algorithm          | ArrayList | LinkedList | Example          |
|--------------------|:---------:|:----------:|:----------------:|
|seek front          | O(1)      | O(1)       |                  |
|seek back           | O(1)      | O(1)       |  next()          |
|seek to index       | O(1)      | O(N)       |  get(), remove() |
|insert at front     | O(N)      | O(1)       |                  |
|insert at back      | O(1)      | O(1)       |  add()           |
|insert after an item| O(N)      | O(1)       |                  |
          
§ ArrayLists are good for write-once-read-many or appenders, but bad at add/remove from the front or middle.
