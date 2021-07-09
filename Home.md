# `mylist` wiki
## Welcome
Welcome to the `mylist` wiki ! This wiki is here to detail and to explain the usage/behavior of all the functions/macros that you can use in your project.

## Short example
Here is a short example, to show you how simple it is to use `mylist`:
### main.c
```c
#include <stdio.h>
#include <stdlib.h>
#include <mylist/generic_list.h>

typedef list_t long_list_t;

static long compute_sum(const long_list_t *numbers)
{
    long result = 0;

    list_foreach(n, numbers) {
        result += NODE_DATA(n, long);
    }
    return result;
}

static long compute_product(const long_list_t *numbers)
{
    long result = 1;

    list_foreach(n, numbers) {
        result *= NODE_DATA(n, long);
    }
    return result;
}

int main(int ac, const char *const av[])
{
    // Create the list
    long_list_t *numbers = generic_list_create(NULL);

    // Add all arguments converted to numbers
    for (int i = 1; i < ac; ++i) {
        generic_list_push_back(numbers, strtol(av[i], NULL, 10), long);
    }
    // Show numbers registered in list
    printf("Numbers registered:\n");
    list_foreach(node, numbers) {
        printf("%ld%s", NODE_DATA(node, long), (node->next) ? ", " : "\n");
    }

    // Do some actions with the list
    printf("Sum: %ld\n", compute_sum(numbers));
    printf("Product: %ld\n", compute_product(numbers));

    // Free all allocated memory
    generic_list_destroy(numbers);
    return (0);
}
```
### In terminal
```
$> make re -s -C lib/mylist
$> gcc -Iinclude main.c -Llib -lmylist
$> ./a.out 1 2 3 4 -1
Numbers registered:
1, 2, 3, 4, -1
Sum: 9
Product: -24
```
