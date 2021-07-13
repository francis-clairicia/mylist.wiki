# Generic linked lists - Add data
```c
#define generic_list_insert(list, index, data, type)
#define generic_list_push_front(list, data, type)
#define generic_list_push_back(list, data, type)
```

## Before all: Why macros ?
And why not ?

Ok, seriously, the purpose of a macro is to copy code with parameter or not. Macros with parameters is here to give the possibility to choose what word should appear in what place. In this case, we can put _anything_ as parameter, like **types** for example.

And that's why I used macros. It is more intuitive to give a data and a type instead of to make horrible things with a `void *`.

There is a second reason explained later in the wiki.

## Description
These 3 macros are used to add a data in a generic list, returning an `int`.
Will return `LIST_SUCCESS` for success, or `LIST_ERROR` in case of error
## `generic_list_push_back`
```c
#define generic_list_push_back(list, data, type)
```
Will put a data at the end of the list.
```c
int main(void)
{
    list_t *list = generic_list_create(NULL); // Empty

    generic_list_push_back(list, 5, int);  // (5) -> NULL
    generic_list_push_back(list, 27, int); // (5) -> (27) -> NULL
    generic_list_push_back(list, -4, int); // (5) -> (27) -> (-4) -> NULL

    generic_list_destroy(list);
    return (0);
}
```
## `generic_list_push_front`
```c
#define generic_list_push_front(list, data, type)
```
Will put a data at the beginning of the list.
```c
int main(void)
{
    list_t *list = generic_list_create(NULL); // Empty

    generic_list_push_front(list, 5, int);  // (5) -> NULL
    generic_list_push_front(list, 27, int); // (27) -> (5) -> NULL
    generic_list_push_front(list, -4, int); // (-4) -> (27) -> (5) -> NULL

    generic_list_destroy(list);
    return (0);
}
```
## `generic_list_insert`
```c
#define generic_list_insert(list, index, data, type)
```
Will put a data at a given index.
The data will take place at that index.
### Positive indexes:
```c
int main(void)
{
    list_t *list = generic_list_create(NULL); // Empty

    generic_list_push_back(list, "5", char *);
    generic_list_push_back(list, "27", char *);
    generic_list_push_back(list, "-4", char *); // ("5") -> ("27") -> ("-4") -> NULL

    generic_list_insert(list, 1, "40", char *); // ("5") -> ("40") -> ("27") -> ("-4") -> NULL
    generic_list_insert(list, 3, "-12", char *); // ("5") -> ("40") -> ("27") -> ("-12") -> ("-4") -> NULL

    // Same behavior as generic_list_push_front for '0' index
    generic_list_insert(list, 0, "6", char *); // ("6") -> ("5") -> ("40") -> ...

    // Give an index greater than or equal to list_len(list) is same as generic_list_push_back
    generic_list_insert(list, 356, "98", char *); // ... -> ("-12") -> ("-4") -> ("98") -> NULL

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
    generic_list_push_back(list, "-4", char *); // ("5") -> ("27") -> ("-4") -> NULL

    // Same behavior as generic_list_push_back for '-1' index
    generic_list_insert(list, -1, "-12", char *); // ("5") -> ("27") -> ("-4") -> ("-12") -> NULL

    generic_list_insert(list, -2, "46", char *); // ... -> ("-4") -> ("46") -> ("-12") -> NULL

    // Give an index lesser than or equal to (-list_len(list)) is same as generic_list_push_front
    generic_list_insert(list, -256, "9", char *); // ("9") -> ("5") -> ("27") -> ...

    generic_list_destroy(list);
    return (0);
}
```