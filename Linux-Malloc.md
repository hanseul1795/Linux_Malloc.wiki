Memory Management Project

Goal: Implement Malloc/Free functions in Linux environment

Criteria
1- Use C language
2- No memory leaks tested on valgrind
3- Use doubly linked list
4- No error(s) tested on g++ -Wextra -Wall -Werror
5- Obviously, use of malloc/free is not allowed

Why this project?
Memory management is “the must-know” subject for all programmer.
Bad memory management means bad program/programmer.

Tools/functions used
IDE: CLION

Libraries:
1- stdbool.h for to check weather a block is free or not
2- zconf.h for use of sbrk function
3- stdlib.h for use of NULL and size_t

Compiling/git related:
1- g++ with -Wextra -Wall -Werror flags
2- Makefile(command) Cmake(Clion)
3- .gitignore