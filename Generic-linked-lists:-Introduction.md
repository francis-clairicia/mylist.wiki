# Generic linked lists - Introduction
```c
#include <mylist/generic_list.h>
```
## Description
A generic linked list is a list that can contain any type of data (numbers, pointers, structures) at any moment.
### Warning
Unlike Python or C++ where you can retrieve the type of a data at runtime, the C language does not provide that feature.
So, in order to avoid bugs, it is recommended to make a list with the same data type for each node.

## Usage
Here is a simple example:
```c
#include <stdlib.h>
#include <mylist/generic_list.h>

int main(void)
{
    // Create a new list using generic_list_create
    // For now, we'll give NULL as argument
    list_t *list = generic_list_create(NULL);

    /* Do some stuff */

    // Delete the entire list
    generic_list_destroy(list);
    return (0);
}
```

## Data type
As I say, a generic list can take any type of data at any moment.
```c
#include <stdio.h>
#include <stdlib.h>
#include <mylist/generic_list.h>

int main(int ac, char *const av[])
{
    // Create the list
    list_t *list = generic_list_create(NULL);

    // Push pointers in list
    for (int i = 1; i < ac; ++i) {
        generic_list_push_back(list, av[i], char *);
    }
    // Retrieve the pointers in list
    printf("Arguments list:\n");
    list_foreach(node, list) {
        printf("'%s'%s", NODE_DATA(node, char *), (node->next) ? ", " : "\n");
    }

    // Remove all the nodes, making the list empty
    list_clear(list);

    // Push numbers in the same list
    for (int i = 1; i < ac; ++i) {
        generic_list_push_back(list, strtol(av[i], NULL, 10), long);
    }
    // Retrieve these numbers
    printf("Numbers registered:\n");
    list_foreach(node, list) {
        printf("%ld%s", NODE_DATA(node, long), (node->next) ? ", " : "\n");
    }

    // Free all allocated memory
    generic_list_destroy(list);
    return (0);
}
```
Output:
```
$> ./a.out 1 2 3 4
Arguments list:
'1', '2', '3', '4'
Numbers registered:
1, 2, 3, 4
```