# Generic linked lists - Find data
```c
#define generic_list_find(list, data, type)
#define generic_list_find_cmp(list, data, type, comparator)
#define generic_list_contains(list, data, type)
```
## Description
These 3 macros are used to find a data in a generic list.

`generic_list_find` and `generic_list_find_cmp` return a `const node_t *`.

`generic_list_contains` returns an `int`.

## `generic_list_find`
```c
#define generic_list_find(list, data, type)
```
Will find the first occurrence of a data by bytes per bytes comparison, and return a pointer to the node, or `NULL`
if the data was not found
```c
int main(void)
{
    list_t *list = generic_list_create(NULL);

    generic_list_push_back(list, 5, int);
    generic_list_push_back(list, 27, int);
    generic_list_push_back(list, -4, int);

    printf("node pointer: %p\n", generic_list_find(list, 5, int));
    // "node pointer: {the first node address}"
    printf("node pointer: %p\n", generic_list_find(list, 42, int));
    // "node pointer: (nil)"

    generic_list_destroy(list);
    return (0);
}
```
### Data type
The data must have the same type (or at least the same size)
```c
int main(void)
{
    list_t *list = generic_list_create(NULL);

    generic_list_push_back(list, 5, int);
    generic_list_push_back(list, 27, int);
    generic_list_push_back(list, -4, int);

    printf("node pointer: %p\n", generic_list_find(list, 5, unsigned int));
    // "node pointer: {the first node address}"
    printf("node pointer: %p\n", generic_list_find(list, 5, long int));
    // "node pointer: (nil)"

    generic_list_destroy(list);
    return (0);
}
```
### Warning about list of pointers
Call `generic_list_find` for pointers will check **the address**, not the pointed data.
```c
int main(void)
{
    list_t *list = generic_list_create(NULL);
    const char str1[] = "abcdef";
    const char str2[] = "abcdef";

    generic_list_push_back(list, str1, char *);

    printf("node pointer: %p\n", generic_list_find(list, str1, char *));
    // "node pointer: {the first node address}"
    printf("node pointer: %p\n", generic_list_find(list, str2, char *));
    // "node pointer: (nil)"

    generic_list_destroy(list);
    return (0);
}
```

## `generic_list_find_cmp`
```c
#define generic_list_find_cmp(list, data, type, comparator)
```
### Comparators
```c
typedef int (*data_cmp_t)(const void *, const void *);
```
The `comparator` parameter must be a pointer to a function to use to match a data with one of those in the list.

There is all specifications about a `data_cmp_t` function:
- The 1st argument is a pointer to the node data
- The 2nd argument is a pointer to the data given as argument for `generic_list_find_cmp`
- The function must return `0` if the data matches, else a non-zero value.

### Example
```c
static int int_cmp(const int *first, const int *second)
{
    return (*first) - (*second);
}

int main(void)
{
    list_t *list = generic_list_create(NULL);

    generic_list_push_back(list, 5, int);
    generic_list_push_back(list, 27, int);
    generic_list_push_back(list, -4, int);

    printf("node pointer: %p\n", generic_list_find_cmp(list, 5, int, &int_cmp));
    // "node pointer: {the 1st node address}"

    generic_list_destroy(list);
    return (0);
}
```
### Data type
The data doesn't need to have the same type as those in the list:
```c
typedef enum
{
    USER_STUDENT,
    USER_TEACHER
} user_type_t;

typedef struct
{
    user_type_t type;
    const char *name;
} user_t;

static int add_new_user(list_t *list, user_type_t type, const char *name)
{
    user_t user = {.type = type, .name = name};

    return generic_list_push_back(list, user, user_t);
}

static int user_cmp_with_type(const user_t *user, const user_type_t *type)
{
    if (user->type == *type)
        return 0;
    return 1;
}

int main(void)
{
    list_t *list = generic_list_create(NULL);
    const node_t *node = NULL;

    add_new_user(list, USER_TEACHER, "Mickael");

    node = generic_list_find_cmp(list, USER_TEACHER, user_type_t, &user_cmp_with_type);
    if (node != NULL) {
        printf("We found a teacher: %s\n", NODE_DATA(node, user_t).name);
    } else {
        printf("Teacher not found\n");
    }

    node = generic_list_find_cmp(list, USER_STUDENT, user_type_t, &user_cmp_with_type);
    if (node != NULL) {
        printf("We found a student: %s\n", NODE_DATA(node, user_t).name);
    } else {
        printf("Student not found\n");
    }

    generic_list_destroy(list);
    return (0);
}
```
Output:
```
$> ./a.out
We found a teacher: Mickael
Student not found
```
### Warning about list of pointers
There is nothing to distinguish scalars and structures from pointers.
```c
static int list_str_cmp(const char *const *s1, const char *const *s2)
{
    return strcmp(*s1, *s2);
}

int main(void)
{
    list_t *list = generic_list_create(NULL);
    const char str1[] = "abcdef";
    const char str2[] = "abcdef";

    generic_list_push_back(list, str1, char *);

    printf("node pointer: %p\n", generic_list_find_cmp(list, str1, char *, &list_str_cmp));
    // "node pointer: {the first node address}"
    printf("node pointer: %p\n", generic_list_find_cmp(list, str2, char *, &list_str_cmp));
    // "node pointer: {the first node address}"

    generic_list_destroy(list);
    return (0);
}
```

## `generic_list_contains`
```c
#define generic_list_contains(list, data, type)
```
Will find a data in a generic list and return `LIST_TRUE` if the data was found, `LIST_FALSE` otherwise.
```c
#define BOOL_STR(v) ((!(v)) ? "false" : "true")

static void print_found_value(const list_t *list, int value)
{
    printf("%d in list: %s\n", value, BOOL_STR(generic_list_contains(list, value, int)));
}

int main(void)
{
    list_t *list = generic_list_create(NULL);

    generic_list_push_back(list, 5, int);
    generic_list_push_back(list, 27, int);
    generic_list_push_back(list, -4, int);

    print_found_value(list, 5);
    print_found_value(list, 40);

    generic_list_destroy(list);
    return (0);
}
```
Output:
```
$> ./a.out
5 in list: true
40 in list: false
```

# Generic linked lists - Remove data
```c
#define generic_list_remove(list, data, type)
#define generic_list_remove_cmp(list, data, type, comparator)
```
## Description
These 2 macros find a data using `generic_list_find` and remove the found node from the list, returning an `int`.

Will return `LIST_SUCCESS` if a node was found and deleted, `LIST_ERROR` otherwise.
### Example
```c
int main(void)
{
    list_t *list = generic_list_create(NULL); // Empty

    generic_list_push_back(list, 5, int);
    generic_list_push_back(list, 27, int);
    generic_list_push_back(list, -4, int); // (5) -> (27) -> (-4)

    generic_list_remove(list, 27, int); // (5) -> (-4)

    generic_list_destroy(list);
    return (0);
}
```