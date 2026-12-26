# Python-Assignments

## Task 1: Product Collections (Lists & Tuples)

1. Create a list named products containig at least 6 product names (strings).
2. Create a tuple named sample_product that stores (product_name,price,category) for one product.
3. Print the 2nd and last product from products list.
4. Append two new product names to products and then print the updated list.
Extra(Optional): Convert sample_product into a list, change its price, and convert it back to a tuple.

## Task 2: ctegories (sets)

1. From your products list, create a set of categories called categories_set.(If product names do not contain categories, create a short parallel list categories = [..] with matching length and use that.)
2. Demonstrate adding a new category to the set and show that duplicates are ignored.
3. Show how to check whether  a category exists in the set (print a boolean result).
Extra (Optional): Show how to get the total number of unique categories using a set.

## Task3: Product Pricing (Dictionaries)

1. Create a dictionary price_dict where keys are product names and values are prices(integers or floats). Include at least 6 entries.
2. Write small code blocks to:
Add a new product with price to price_dict.
   - Update the price of an existing product.
   - Remove a product by name (handle the case when the product does not exist).
3. print the average price of all products (use only dictionary operations and basic arithmetic).
Extra (Optional): Print the product with both the maximum and minimum prices.

## Task4: Combined Operations

1. Using the products list and price_dict, create a list of tuples named catalog where each tuple is (product_name,price,category).
2. From catalog, create a new dictionary category_to_products that maps each category to a list of products names in that category.
3. Print all products that belong to the category that has the maximum number of Products.
