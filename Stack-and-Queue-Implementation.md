## `stack.c`
stack.c implements push and pop functions.

### _`void push(LIST_NODE** headptr, WORD_NODE* n)`_
_headptr_ is a pointer to the top node on the stack, and _n_ is the data item to be added. **_push_** adds a new node containing _n_ to the top of the stack and updates _headptr_ to hold the address of the new top of the stack.

### _`WORD_NODE* pop(LIST_NODE** headptr)`_
_headptr_ is a pointer to the top node on the stack. **_pop_** returns the data that is on top of the stack. It also removes the top node of the stack and updates _headptr_ to hold the address of the new top. Finally, it frees any memory that is no longer being used.

***
## `queue.c`
queue.c implements enqueue and dequeue functions.

### _`void enqueue(LIST_NODE** headptr, LIST_NODE** tailptr, WORD_NODE* data)`_
_headptr_ and _tailptr_ are pointers to the first and last nodes in the queue, and _data_ is the data item to be added. **_enqueue_** adds a new node containing _data_ to the end of the queue and updates _headptr_ and _tailptr_ to hold the addresses of the new first and last nodes in the queue.

### _`WORD_NODE* dequeue(LIST_NODE** headptr, LIST_NODE** tailptr)`_
_headptr_ and _tailptr_ are pointers to the first and last nodes in the queue. **_dequeue_** returns the data that is at the front of the queue. It also removes the first node in the queue and updates _headptr_ and _tailptr_ to hold the addresses of the new first and last nodes in the queue. Finally, it frees any memory that is no longer being used.