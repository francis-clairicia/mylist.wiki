# Generic linked lists - Add data
```c
#define generic_list_insert(list, index, data, type)
#define generic_list_push_front(list, data, type)
#define generic_list_push_back(list, data, type)
```
Until now, we see a lot of examples which use `generic_list_push_back` to add an element in the linked list.

Now it's time to explain it, and to explain how to add an element properly.

## Before all: Why macros ?
And why not ?

Ok, seriously, the purpose of a macro is to copy code with parameter or not. Macros with parameters is here to give the possibility to choose what word should appear in what place. In this case, we can put _anything_ as parameter, like **types** for example.

And that's exactly why I used macros. It is more intuitive to give a data and a type instead of to make horrible things with a `void *`.

There is a second reason explained later in the wiki.

## Description
WIP