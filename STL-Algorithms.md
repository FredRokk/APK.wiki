# Exercise 1 `istream_operator` and `ostream_operator`
## Exercise 1.1 Updating file reading
Inspect the code brought to your disposal. Currently all Product class objects are read in function `productDBRead()` using an old style loop.
Use the newly learned `std::istream_iterator` to read the file. (Hint: Use `std::back_inserter()` - Why?)

Remember to test and verify
***
To make the read code more compact, we need to define 2 new `istream_iterators`, one for the file itself, and one for end of stream or eos.
After that, `std::copy()` can be used to push the database contents into the ProductList vector

```c++

void productDBRead(ProductList &pl, const std::string &fileName)
{
  pl.clear();
  std::ifstream pFile(fileName.c_str());
  std::istream_iterator<Product> fileItr(pFile);
  std::istream_iterator<Product> eos;
  std::copy(fileItr, eos, std::back_inserter(pl));
}
```
After compilation, we can se that the program does as we expect(**Note:** _product.db needs to have the file path for it to work_)
![Output from code pt. 1](https://i.imgur.com/4rxdC6I.png)
## Exercise 1.2 Updating printout
The same old style is used for writing to `std::cout` in function `printAll()` - update the function
such that it uses `std::ostream_iterator`.
***
Now to use the `ostream_iterator` we have to once again use `std::copy()` to print to terminal
```c++
void printAll(const ProductList &pl)
{
  std::cout << "##################################################"
            << std::endl;
  std::cout << "Printing out all products..." << std::endl;
  std::cout << "----------------------------" << std::endl;

  std::ostream_iterator<Product> plItr (std::cout, "\n");
  std::copy(pl.begin(), pl.end(), plItr);

  std::cout << "##################################################"
            << std::endl;
}
```

The output looks like this:

![Output from code pt. 2](https://i.imgur.com/dwQmJtO.png)
## Exercise 1.3 Adding an item
Currently we can only read from the file and print out the contents. Next thing to do would
naturally be to add an item.
Add the missing code in `addItem()`
***
In our `addItem()` fuction, we ask for the name, price and quantity. That information we use to make a `Product` object, after that its simply pushed onto the `ProductList` Vector

```c++
void addItem(ProductList &pl) 
{
  std::string productName;
  float price;
  unsigned int sold;

  std::cout << "Please enter name for new Item: ";
  std::cin >> productName;

  std::cout << std::endl << "Please enter price for: " << productName << " ";
  std::cin >> price;

  std::cout << std::endl << "Please enter quantity sold: ";
  std::cin >> sold;

  Product P(productName, price, sold);
  pl.push_back(P);
}
```

![Output from code pt. 3](https://i.imgur.com/njGroj7.png)

## Exercise 1.4: Writing product list to file
Having performed changes to the product list, we need to be able to save it for future use.
Use `std::ostream_iterator` in `productDBWrite()` to perform the deed.
***
Before we can begin writing into the database `product.db`, we have to first read the current contents into a temporary product vector. Thereafter we can append the `ProductList` onto the temp vector. After that the Database can be written into.
```c++
void productDBWrite(const ProductList &pl, const std::string &fileName)
{
  std::vector<Product> tempVec;
  productDBRead(tempVec, fileName);
  tempVec.insert(tempVec.end(), pl.begin(), pl.end());
  std::ofstream pFile(fileName.c_str());
  std::copy(tempVec.begin(), tempVec.end(), std::ostream_iterator<Product>(pFile, "\n"));
}
```
![Output from code pt. 4](https://i.imgur.com/r4HfEPR.png)

Pictured above we can see that the database has been updated with the product FredRokk