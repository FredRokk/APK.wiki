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
For adding items just simply make an `ofstream` and use `std::copy()` to write into the database
```c++
/**
   Write data to db file
*/
void productDBWrite(const ProductList &pl, const std::string &fileName)
{
  std::ofstream pFile(fileName.c_str());
  std::copy(pl.begin(), pl.end(), std::ostream_iterator<Product>(pFile, "\n"));
}
```
![Output from code pt. 4](https://i.imgur.com/r4HfEPR.png)

Pictured above we can see that the database has been updated with the product FredRokk

# Exercise 2 Algorithmic manipulations
## Exercise 2.1: To few items sold...
Inspecting the product list it becomes evident that not all products are equally highly valued.
In this trial of times we wish only to have products in stock that actually sell well.
Complete the function `printPoorlySellingProducts()` with a printout that only contains those
products that have sold fewer than 10 in all.
Use `std::remove_copy_if()` for copying those that are desired and `std::ostream_iterator` for
writing to `std::cout`.
***
To get the poorly selling items, we simply have to use `std::remove_copy_if()` to remove the items that ARE selling. As the last argument of `std::remove_copy_if()` we need to make a lambda function, a function that is only defined in this functioncall. Lambdas don't need to be declared before use, its therefore its good to use in this context.

```c++
/**
 * Print poorly selling products
 */
void printPoorlySellingProducts(const ProductList &pl)
{
  std::cout << "##################################################"
            << std::endl;
  std::cout << "Printing out bad selling products..." << std::endl;
  std::cout << "----------------------------" << std::endl;

  std::remove_copy_if(pl.begin(), pl.end(),
                      std::ostream_iterator<Product>(std::cout, "\n"),
                      [](Product p) { return p.sold() >= 9; });

  std::cout << "##################################################"
            << std::endl;
}
```

![Output from code pt. 5](https://i.imgur.com/9y2AZUl.png)

As we can see the function does what it is meant to.
## Exercise 2.2: Discount
In the following two exercises a discount is set on the products using two different approaches.
### Exercise 2.2.1: Manipulating each element using `std::for_each()`
Use `std::for_each()` and set a new price on each product based on a discount of 10%.
Again to try different solutions, two are sought.
* Using a functor, where the overloaded function operator has the following signature: `void operator()(Product& p)`
* Using a lambda
Implement your solution(s) are to be implemented in `addDiscountUsingForEach()`. Test each
and verify that they work.
***
In this exercise were using a lambda, since thats the most simple to use.
We use a `std::for_each()` to discount every item by 10%, then the lambda, takes the price and multiply it by 0.9, since thats the same as subtracting 10%.
```c++
/**
 * Set a discount on all products - Using for_each()
 */
void addDiscountUsingForEach(ProductList &pl)
{
  std::for_each(pl.begin(), pl.end(), [](Product &p) {
    float price = p.price();
    p.setPrice(price * 0.9);
  });
}
```
the prices of the products on the database is:
```
Highland_Park 200 23
Glenlivet 150 12
Chivas_Regal 100 5
FredRokk 69 55
test 19 10
```
![Output from code pt. 6](https://i.imgur.com/4c1uqET.png)

As you can see, the price has been lowered by 10%