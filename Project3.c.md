**_project3.c_** handles all of the main logic for the program, and user input and output.
The **_project3.c_** file utilizes **_stack.c_** and **_queue.c_**.


## Global Variables
* _**WORD_NODE****_ _**_nodelist**_ – an array of pointers to WORD_NODES, where each
WORD_NODE corresponds to a word in the input file
* _**BOOL**** **_adj**_ – the adjacency matrix that lets us represent the words as a graph.
Each _adj[i][j] is true if _nodelist[i]->word and _nodelist[j]->word differ by exactly
one letter, and is false otherwise.
* _**int _numwords**_ – the number of words (as read from the input file). _nodeList
will be size _numwords, and _adj will be size _numwords by _numwords.

## Methods
### `int main(int argc, char* argv[])`
Reads the input file, initializes the global variables (__numwords_, __nodelist_, __adj_), and repeatedly prints the shortest path between two user input words. 


### `WORD_NODE* get_word(char* word)`
Returns the WORD_NODE in _nodelist whose word field matches the word parameter.

### `void build_adj(WORD_NODE* n)`
Initializes column n->index in the _adj 2D array. Each _adj[i][n->index] should is true if _nodelist[i]->word and n->word differ by exactly one letter and is false otherwise.

### `BOOL bfs(NODE_WORD* start, NODE_WORD* stop)`
Uses breadth-first search to find the shortest path from start to stop, and returns whether a path was found. 

### `void print_results(NODE_WORD* start, NODE_WORD* stop)`
Uses a stack to print the words in the shortest path from start->word to stop->word. 