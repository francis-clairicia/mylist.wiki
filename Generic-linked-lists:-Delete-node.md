# Generic linked lists - Delete node
```c
#define list_pop(list, index)
#define list_pop_front(list)
#define list_pop_back(list)
#define list_clear(list)
```
## Description
There 5 macros are used to delete one or all node(s) in a list, returning `void`.

## `list_pop_front`
Will delete the first node (if there is one).
```c
int main(void)
{
    list_t *list = generic_list_create(NULL); // Empty

    generic_list_push_back(list, 5, int);
    generic_list_push_back(list, 27, int);
    generic_list_push_back(list, -4, int); // (5) -> (27) -> (-4)

    list_pop_front(list); // (27) -> (-4)

    generic_list_destroy(list);
    return (0);
}
```

## `list_pop_back`
Will delete the last node (if there is one).
```c
int main(void)
{
    list_t *list = generic_list_create(NULL); // Empty

    generic_list_push_back(list, 5, int);
    generic_list_push_back(list, 27, int);
    generic_list_push_back(list, -4, int); // (5) -> (27) -> (-4)

    list_pop_back(list); // (5) -> (27)

    generic_list_destroy(list);
    return (0);
}
```

## `list_pop`
Will delete a node at a given index if a node is present at that index.
### Positive indexes
```c
int main(void)
{
    list_t *list = generic_list_create(NULL); // Empty

    generic_list_push_back(list, "5", char *);
    generic_list_push_back(list, "27", char *);
    generic_list_push_back(list, "-4", char *); // ("5") -> ("27") -> ("-4")

    /*
    All the list_pop result description will be the result just after
    the last generic_push_back call.
    */

    list_pop(list, 0); // ("27") -> ("-4")
    list_pop(list, 1); // ("5") -> ("-4")
    list_pop(list, 2); // ("5") -> ("27")
    list_pop(list, 3); // ("5") -> ("27") -> ("-4")
    list_pop(list, 999); // ("5") -> ("27") -> ("-4")

    generic_list_destroy(list);
    return (0);
}
```
### Negative indexes
```c
int main(void)
{
    list_t *list = generic_list_create(NULL); // Empty

    generic_list_push_back(list, "5", char *);
    generic_list_push_back(list, "27", char *);
    generic_list_push_back(list, "-4", char *); // ("5") -> ("27") -> ("-4")

    /*
    All the list_pop result description will be the result just after
    the last generic_push_back call.
    */

    list_pop(list, -1); // ("5") -> ("27")
    list_pop(list, -2); // ("5") -> ("-4")
    list_pop(list, -3); // ("27") -> ("-4")
    list_pop(list, -4); // ("5") -> ("27") -> ("-4")
    list_pop(list, -256); // ("5") -> ("27") -> ("-4")

    generic_list_destroy(list);
    return (0);
}
```

## `list_clear`
Will delete all the nodes contained in a linked list.
The order of deletion (from beginning to end or from end to beginning) depends on the implementation.

For the 3 default lists, the order is from beginning to end.
```c
int main(void)
{
    list_t *list = generic_list_create(NULL); // Empty

    generic_list_push_back(list, 5, int);
    generic_list_push_back(list, 27, int);
    generic_list_push_back(list, -4, int); // (5) -> (27) -> (-4)

    list_clear(list); // Make the list empty

    generic_list_destroy(list);
    return (0);
}
```