![CircularDoublyList](https://user-images.githubusercontent.com/36778393/84339772-677fef80-ab5c-11ea-9cd7-211d5c55169b.png)

## LinearStructure
Abstract parent class that is extended from every list. Its only function is to store the length of the list.
 
## LinkedList
Abstract parent class with methods that are extended to all the other data structures, except the Stack.
Most methods declared on it are abstract and it serves mostly as a template for other data structures to extend its methods.
Bellow you can see a detailed explanation of each one:

* clear():
Deletes all data and nodes of the structure
* getHead():
Returns the item at the beginning of the list
* getLast():
Returns the last item of the list
* get(index):
Returns a node on the list corresponding to the integer that is provided, serving as an index
* add(data) / add(data, index):
Adds an item to the list, in the last position if no index is specified
If an index is specified it will add it to the corresponding index, and move all other nodes that follow after it.
* remove(index):
Removes an item from the list on the specific node indicated by the index 
in its parameter
 
## SinglyList
Linear data structure, perhaps the one we used the most in the development of the game.It’ll store a variable number of items, with each node having a reference to the next one
 
## DoublyList
Linear data structure that can return either a previous or next reference. However, if the end is reached it will return null, the same as if you are in the first node and attempt to return the previous one.
 
## CircularList
A linear data structure that can be traversed in a single direction, and will return to the first item on the list if the pointer reaches the end, instead of pointing null.
	
 
## CircularDoublyList
A linear data structure that can be traversed in both directions, meaning that each node has a pointer to the previous node, and also a pointer to the next node. It will return to the first item on the list if the pointer reaches the end or “tail” of the list.
 
 
## Stack
A linear data structure used in the events. It will only pull out the last item that was added to the list on a last-in-first-out manner (LIFO).
