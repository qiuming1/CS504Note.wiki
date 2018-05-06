### JCF - Java Collection Framework
    => Java container framework
    => contain a set of classes interfaces the implement or library of classes
      commonly variable collection data structure.

    - unified architecture representing and manipulating collections
    => interfaces define contracts
    => implementations
    => alrgrathims : searching or sorting
### Advantages
    -> save time : reduce reduage programs effort
    -> cost
    -> learning is easier
    -> reuse
    -> interoprability
### interfaces
    collections interface are generic data type which user specify the data type(Object)
![collection](http://javaconceptoftheday.com/wp-content/uploads/2014/11/CollectionHierarchy.png?x70034)

### Collection
**Set**

    - collection cannot contain duplicate elements eg: ID, student, schedule
**List**

    - an ordered collection
    - maintains add order
    - can contain duplicates
    - access elements through indexing
**Queue**
  
    - follow FIFO first in first out
    - eg: line, ticked
    - method: add, pull, removed the head of the queue
**Deque**

    - same as queue
    - FIFO: first in first out
    - LIFP: last in first out( stack)
**Stack**

    - data structure
    - First in Last out (FILO)
    - similar to trays in a cafeteria
    - method : push, pop peek(peak at next element)
**Map**
  
    - Object that maps to a key-value pair
    - a map cannot contain duplicate keys

**SortedSet** -> maintains it's elements in ascending order

**SortedMap** -> a map contains keys sorted in ascending order
    LinkedHashMap 保留输入原有顺序
    HashMap 无规则
    TreeMap 有顺序
    TreeSet 有顺序
    LinkedHashSet 保留输入原有顺序