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

### Node.java
class Node {

	String str;
	Node next;
	
	Node(){
		this.str ="";
		this.next = null;
	}
	
	Node(String str){
		this.str=str;
		this.next =null;
	}
}
### MyLinkedList.java
public class MyLinkedList {

	private Node head;
	
	MyLinkedList(){
		this.head = null;
	}
	
	public void add(Node n) {
		if(head ==null) {
			head =n;
		}else {
			Node trav = head;
			while(trav.next !=null) {
				trav = trav.next;
			}
			trav.next=n;
		}
	}
	
	public void add(int index, Node n) {
		if(index ==0) {
			n.next=head;
			head =n;
		}else {
			Node trav = head;
			int count =0;
			while(count<index -1) {
				trav = trav.next;
				count++;
			}
			n.next=trav.next;
			trav.next=n;
		}
	}
	
	public void printLinkedList() {
		Node trav = head;
		while(trav != null) {
			System.out.print(trav.str + " ");
			trav=trav.next;
		}
		System.out.println();
	}
	
	//delete
	public void delete(int index) {
		Node trav = head;
		if(index ==0) {
			head = head.next;
			trav.next =null;
			trav = null;
		}else {
			int count =0;
			while(count <index-1) {
				trav= trav.next;
				count++;
			}
			Node delNode = trav.next;
			trav.next = trav.next.next;
			delNode.next =null;
			delNode =null;
		}
	}
	
	//size
	public int size() {
		Node trav = head;
		int count =0;
		while(trav != null) {
			trav = trav.next;
			count++;
		}
		return count;
	}
	
	//get Node
	public Node get(int index) {
		Node trav = head;
		int count=0 ;
		while(count <index) {
			trav = trav.next;
			count++;
		}
		return trav;
	}
}
### MyLinkedListTest.java
public class MyLinkedListTest {

	public static void main(String[] args) {
		MyLinkedList ml = new MyLinkedList();
		ml.add(new Node("Bill"));
		ml.add(new Node("Jill"));
		ml.add(new Node("Sill"));
		
		ml.printLinkedList();
		
		ml.add(1,new Node("Tom"));
		ml.printLinkedList();
		
		ml.add(0,new Node("Bec"));
		ml.printLinkedList();
		
		ml.add(5,new Node("Bec"));
		ml.printLinkedList();
		
		ml.delete(1);
		ml.printLinkedList();
		
		System.out.println(ml.size());
	}
}