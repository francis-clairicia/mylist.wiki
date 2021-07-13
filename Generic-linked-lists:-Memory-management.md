# Generic linked lists - Memory management
## Initialization
```c
typedef void (*node_dtor_t)(void *);

list_t *generic_list_create(node_dtor_t destructor);
```
The `generic_list_create` function will allocate a new list structure.

## Destruction
```c
void generic_list_destroy(list_t *list);
```
This function, in addition to call `list_clear` to delete all the nodes, will `free` the structure allocated by `generic_list_create`.
```c
int main(void)
{
    list_t *list = generic_list_create(NULL);

    /* Do some stuff */

    generic_list_destroy(list);

    /* 'list' can no longer be used */
}
```

## Node data destructor
The `destructor` must be a function to use to free a node data stored in the list when a node is destroyed (by `list_pop` for example).

Because all the data stored in the list is allocated by `malloc` so:
```c
list_t *list = generic_list_create(NULL);
```
is equivalent to:
```c
#include <stdlib.h>

list_t *list = generic_list_create(&free);
```

There is all the specifications about a `node_dtor_t` function **for a generic list** below:
- This function will take a pointer to the data allocated.
- This function **MUST** `free` the given pointer.

```c
#include <stdio.h>
#include <stdlib.h>
#include <mylist/generic_list.h>

static void destroy_int(int *value)
{
    printf("Destroying a node containing %d\n", *value);
    free(value);
}

int main(void)
{
    list_t *list = generic_list_create((node_dtor_t)&destroy_int);

    generic_list_push_back(list, 5, int);
    generic_list_push_back(list, 27, int);
    generic_list_push_back(list, -4, int);
    generic_list_destroy(list); // Will not have double free()
    return (0);
}
```
Output:
```
$> ./a.out
Destroying a node containing 5
Destroying a node containing 27
Destroying a node containing -4
```
### Warning about list of pointers
There is nothing to distinguish scalars and structures from pointers.
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <mylist/generic_list.h>

static void destroy_str(char **value) // Will receive a pointer to a pointer
{
    printf("Destroying a node containing `%s`\n", *value);
    free(*value); // Free the data allocated by strdup()
    free(value);
}

int main(void)
{
    list_t *list = generic_list_create((node_dtor_t)&destroy_str);

    generic_list_push_back(list, strdup("a"), char *);
    generic_list_push_back(list, strdup("b"), char *);
    generic_list_push_back(list, strdup("c"), char *);
    generic_list_destroy(list);
    return (0);
}
```
Output:
```
$> ./a.out
Destroying a node containing `a`
Destroying a node containing `b`
Destroying a node containing `c`
```
### Example with a structure
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <mylist/generic_list.h>

typedef struct user
{
    char *name;
    unsigned int age;
    char *description;
} user_t;

static int add_new_user(list_t *all_users, const char *name, unsigned int age, const char *description)
{
    user_t user;

    user.name = strdup(name);
    user.age = age;
    user.description = strdup(description);
    return generic_list_push_back(all_users, user, user_t);
}

static void destroy_user(user_t *user)
{
    printf("%s died at %u year(s)-old\n", user->name, user->age);
    free(user->name); // Free the data allocated by strdup()
    free(user->description); // Free the data allocated by strdup()
    free(user);
}

int main(void)
{
    list_t *users = generic_list_create((node_dtor_t)&destroy_user);

    add_new_user(users, "John", 23, "the nth John on this Earth");
    add_new_user(users, "Jack", 42, "the king of Soul");
    add_new_user(users, "Franck", 56, "a simple guy");

    list_foreach(node_user, users) {
        user_t user = NODE_DATA(node_user, user_t);
        printf("Hello I'm %s, %s !\n", user.name, user.description);
    }

    generic_list_destroy(users);
    return (0);
}
```
Output:
```
$> ./a.out
Hello I'm John, the nth John on this Earth !
Hello I'm Jack, the king of Soul !
Hello I'm Franck, a simple guy !
John died at 23 year(s)-old
Jack died at 42 year(s)-old
Franck died at 56 year(s)-old
```