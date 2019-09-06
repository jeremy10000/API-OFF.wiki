# Documentation

Here is the description of the classes and methods of the program.

***

## The program contains six classes :

Application : This class displays the menus and and interacts with other classes.

MyDatabase : Creation and/or connection to the database.

RequestsApi : This class makes requests on the API (OpenFoodFacts) to find foods and save them in the database.

Category : This class performs operations in the "Category" table.

Save : This class performs operations in the "Save" table.

Product : This class performs operations in the "Product" table.

***

## Methods

### Application 

start_menu : Display the first menu.

category_menu : Display categories.

select_product_menu : Ask the user to choose a product.

save_menu : Ask the user to register the products.

***

### MyDatabase

first_connection : When the application is launched, you connect to the database. If the database does not exist, it is created.

create_database : Creation of the database with the file : script.sql.

new_connection : Connection to the database.

new_connection_close : Disconnection from the database.

***

### Category

insert_category : Insert the category names in the database.

show_categories : Search the categories registered in the database.

***

### Save

save_products : Register the proposed product.

show_new_products : Search for products registered by the user.

***

### Product

insert_food : Insert the products (name, description, category, store, url, nutrition_grade) into the database.

show_products : Display the products of a category.

proposition : To offer the user an equivalent or better product.

select_by_nutriscore : Search the registered products according to their nutriscore in the database.

***

### class RequestsApi

my_requests : Make requests on the API (Open food facts)




