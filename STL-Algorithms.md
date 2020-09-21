# Exercise 1 `istream_operator` and `ostream_operator`
## Exercise 1.1 Updating file reading
***
Inspect the code brought to your disposal. Currently all Product class objects are read in function productDBRead() using an old style loop.
Use the newly learned `std::istream_iterator` to read the file. (Hint: Use `std::back_inserter()` - Why?)

Remember to test and verify
***

## Exercise 1.2 Updating printout
***
The same old style is used for writing to `std::cout` in function `printAll()` - update the function
such that it uses `std::ostream_iterator`.
***

## Exercise 1.3 Adding an item
***
Currently we can only read from the file and print out the contents. Next thing to do would
naturally be to add an item.
Add the missing code in `addItem()`
***
