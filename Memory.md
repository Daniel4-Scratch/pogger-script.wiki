Memory in pogger script is basically variables. You can store values in memory and retrieve them later.

### Storing values
There are 3 different memory types in pogger script: integers, strings and booleans. They all have their own functions. 


Types:
- `int` integer value
- `str` string value
- `bool` boolean value
```
TYPE:NAME:VALUE
```
- `TYPE` is the type of the value you want to store
- `NAME` is the name of the value you want to store. This is how you will retrieve the value later.
- `VALUE` is the value you want to store

For example, to store an integer value in memory:
```
int:myInt:10
```

### Retrieving values
To retrieve a value from memory, use `(NAME)` where `NAME` is the name of the value you want to retrieve. 
```
yap:(NAME)
```

### Deleting values
To delete a value from memory, use `del` followed by the name of the value you want to delete.
```
del:NAME
```

### Copying values
To copy a value from one memory variable to another, use `cpy` followed by the name of the memory variable you want to copy from and the name of the memory variable you want to copy to.
```
cpy:FROM:TO
```
or you can just refrence the memory variable you want to copy from using the normal way to store values.
```
TYPE:NAME:(FROM)
```

### User input
Use `inp` to get user input and store it in a memory variable
```
inp:NAME:PROMPT
```

### Random
Use `rnd` to generate a random number between two values
```
rnd:MIN:MAX:OUTPUT
```

### Convert
Use `cnv` to convert a value to another
```
cnv:VALUE:TYPE:OUTPUT
```

### Debugging
Use `mem` to print the value of a memory variable
```
mem
```
Use `memType` to find out the type which a memory variable is
```
memType:NAME
```

### Memory Management
Use `memSave` to save the memory to a file
```
memSave:FILENAME
```
Use `memLoad` to load the memory from a file
```
memLoad:FILENAME
```
Use `memClear` to clear the memory
```
memClear
```