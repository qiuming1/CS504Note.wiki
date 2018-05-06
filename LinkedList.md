### Arrays VS LinkedList
    - arrays are static in length
       -cannot be extended or reduced.
       -get expensive for insertions and deletions.
    -linked list
       - each element(node or link) contains 2 items.
       - data(primative or Object)
       - reference to the next node (structires data together)
       - last node is no reference.
       - entry point to linked list is head or first node.
### Advantage
    - dynamic in structure
    - grow/shrink on demand
    - used for unknown amount of object
### Disadvantage
    - no direct access to the element
    - must traverse list starting at the head of first
    - use more memory
![linkedlist](https://www.geeksforgeeks.org/wp-content/uploads/gq/2013/03/Linkedlist.png)

    - head equals to null (linked list ) is head.
    - always reference on head to traverse to final data;
    - insert: n.next = trav.next;
           trav.next = n;
