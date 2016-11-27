An interface to a list could vary a bit. Here is a summary and the descriptions are below:

* **new_dllist** Creates a new dllist and returns the pointer to the list
* **destroy_dllist** Destroys the dllist and all memory objects that is allocated by the list.
* **clean_dllist** Cleans the dllist so that it is as if it was freshly created.
* **insert_dllist** Insert an element in the list after the element pointed to.
* **append_dllist** Insert an element last in the list.
* **before_dllist** Insert an element in the list before the element pointed to.
* **prepend_dllist** Insert an element first in the list.
* **remove_dllist** Remove element from a list.
* **empty_dllist** Test to see if the list is empty.
* **size_dllist** Counts the number of elements in the list.
* **next_dllist** Returns the next element after the element pointed to, or NULL if it is the last.
* **prev_dllist** Returns the previous element after the element pointed to, or NULL if it is the first.
* **map_dllist** Execute a function on each element in the list.
* **filter_dllist** Returns a new list where the function of each element has returned true.
* **find_dllist** Returns the next elements that has true returned from the argument function.
* **reduce_dllist** Reduces the list into an element. Example would be the sum of the elements in a list.


## new_dllist
The function creates a new empty list where next and previous points to itself and the data pointer is NULL.
The function interface is: `struct DLL* new_dllist();`

