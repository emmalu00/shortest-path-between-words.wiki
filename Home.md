## Project Description
This is a program in C that takes the name of a file as a command-line argument. The input file contains a list of words. The first line of the file is the number of words contained in the file, one per line. The program repeatedly asks the user to enter two words. For each pair of words, the program prints the shortest “path” from the first word to the second. In the path, two words can be connected if they are the same length and they contain exactly the same characters in the same positions except for one. For example, _“cat”_ and _“car”_ can be connected since they only differ by the 3rd letter. On the other hand, _“art”_ and _“arts”_ are not connected since they are not the same length. _“vein”_ and _“vine”_ are not connected even though they contain the same letters, as their letters differ in three different positions. Stacks and queues are implemented in this program.
Here is an example output of the program: 

`Enter starting word: fit`

`Enter stopping word: cat`

`Shortest path from fit to cat:`

`fit`

`sit`

`sat`

`cat`


## Running the Program
The program compiles through the command line with the following statement: 

`make`

This will produce the executable **_project3.c_**

The program will then run through the command line with the following statement:

`./proj3 inputFile`

Here, _inputFile_ is the name of an input file (such as words56.txt).