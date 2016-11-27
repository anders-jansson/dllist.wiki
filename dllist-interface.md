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

(below the first argument to each function except creator takes a `struct DLL* list` argument. This is the list that we operate on so this will not be explained each time)

# Creators and destructors

## new_dllist
The function creates a new empty list where next and previous points to itself and the data pointer is NULL.  
signature: `struct DLL* new_dllist();`

## destroy_dllist
Destroys the dllist and all memory objects that is allocated by the list. The List will not be usable after this call.  
signature: `void destroy_dllist (struct DLL* list, void (*fn_destroy_val)(void *));`  
argument: **fn_destroy_val**, This is a function that gets the pointer of data and is responsible to destroy this element. It could be NULL and then the destroy_dllist will not try to destroy the element.

## clean_dllist
Empty the dllist and all memory objects that is allocated by the list. The List will be usable after this call and is empty.  
signature: `void clean_dllist (struct DLL* list, void (*fn_destroy_val)(void *));`  
argument: **fn_destroy_val**, This is a function that gets the pointer of data and is responsible to destroy this element. It could be NULL and then the clean_dllist will not try to destroy the element.

# Manipulators

## insert_dllist
Insert an element in the list after the element pointed to.  
signature: `struct DLL* insert_dllist (struct DLL* list, struct DLL* after, void* data);`  
argument: **after**, the element that we wish to insert this element after. **data**, the data we should point to.

## append_dllist
Insert an element last in the list.  
signature: `struct DLL* append_dllist (struct DLL* list, void* data);`  next_dllist(list, 
argument: **data**, the data we should point to.

## before_dllist
Insert an element in the list before the element pointed to.  
signature: `struct DLL*  before_dllist  (struct DLL* list, struct DLL* before, void* data);`  
argument: **before**, the element that we wish to insert this element before. **data**, the data we should point to.

## prepend_dllist
Insert an element first in the list.  
signature: `struct DLL*  prepend_dllist (struct DLL* list, void* data);`  
argument: **data**, the data we should point to.

## remove_dllist
Remove element from a list. This will destroy the struct DLL that elem points to, but it will not destroy the data as it will be returned to be handled outside the double linked list. 
signature: `void* remove_dllist (struct DLL* list, struct DLL* elem);`  
argument: **elem**, the element that should be removed from the list.


# Inspectors

## empty_dllist
Test to see if the list is empty.  
signature: `bool empty_dllist (struct DLL* list);`  

Example of a call to check if a list is empty:
```C
if (empty_dllist(list)) {
    /* do something */
}
```

## size_dllist
Counts the number of elements in the list.
signature: `int size_dllist(struct DLL* list);`

Example of a call to get the size of a list:
```C
int len = size_dllist(list);
```

## next_dllist
Returns the next element after the element pointed to, or NULL if it is the last.  
signature: `struct DLL* next_dllist (struct DLL* list, struct DLL* elem);`  
argument: **elem**, the element that we wish to find the next element from.

Example, walk the list:
```C
for (struct DLL* at = next_dllist(list, list); at; at = next_dllist(list, at)) {
    /* do something here */
}
```
or
```C
struct DLL* at = next_dllist(list, list);
while (at!=NULL) {
    /* do something */
    at = next_dllist(list, at);
}
```

Example, test if element is the last in list:
```C
if (next_dllist(list, at) == NULL) {
   /* do something */
}
```

## prev_dllist
Returns the previous element after the element pointed to, or NULL if it is the first.  
signature: `struct DLL* prev_dllist (struct DLL* list, struct DLL* elem);`  
argument: **elem**, the element we wish to follow the prev pointer on.

Example, walk the whole list backwards:
```C
for (struct DLL* at = prev_dllist(list, list); at; at = prev_dllist(list, at)) {
    /* do something here */
}
```

# Higher order functions

## map_dllist
Execute a function on each element in the list.  
signature: `void map_dllist (struct DLL* list, void (*fn)(void *));`  
argument: **fn**, this is the function that should be called on each data element.

Example: add 1 to each element in the list:
```C
void add_one(int* a) {
    *a ++;
}
map_dllist(list, add_one)
```

## filter_dllist
Returns a new list where the function of each element has returned true.  
signature: `struct DLL* filter_dllist (struct DLL* list, bool (*fn)(void *val));`
argument: **fn**, a function that returns true or false for each element in the list that tells if the data element should be part of the new list.

Example, get a list of all element that is even in a list:
```C
bool is_even(int* val) { 
    return *val % 2 == 0;
}

struct DLL* evenlist = filter_dllist(list, is_even);
```


## find_dllist
Returns the next elements that has true returned from the argument function.  
signature: `struct DLL* find_dllist (struct DLL* list, bool (*fn)(void *val), struct DLL* after);`  
argument: **fn**, a function that returns true if we have found the element we are looking for. **after** is the element we start to search on.

Example, find all odd numbers:
```C
bool is_odd(int* val) {
    return *val % 2 == 1;
}
for (struct DLL* at = find_dllist(list, is_odd, list); at; at=find_dllist(list, is_odd, at)) {
    printf("Found odd number %d\n", *(int*)at->data);
}
```

## reduce_dllist
Reduces the list into an element. Example would be the sum of the elements in a list. 
signature: `void* reduce_dllist (struct DLL* list, void* (*fn)(void *val, void *reduct), void *initial);`  
argument: **fn**, is a function that will be called on each element with a current cumulation from the initial element. **initial** is the element accumulation that we start on.

Example, sum of integers:
```C
int* sum_int_ptr(int* val, int* acc) {
    *acc += *val; 
    return acc;
}
int result = 0, sum;
sum = *reduce_dllist(sum_int_ptr, &result);
```