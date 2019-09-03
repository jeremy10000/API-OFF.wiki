# Documentation

The program contains two classes.

class Application: This class displays the menus and makes requests on API (OpenFoodFacts).

class MyDatabase: This class performs requests in the database.

***

## Methods (class Application)

start_menu : Display the first menu.

category_menu : Display categories.

select_product_menu : Ask the user to choose a product.

save_menu : Ask the user to register the products.

save_product_menu : View registered products.

my_requests : Make requests on the API.


***

## Methods (class MyDatabase)

first_connection : When the application is launched, you connect to the database. If the database does not exist, it is created.

create_database : Creation of the database with the file : script.sql.

insert_category : Insert the category names in the database.

insert_food : Insert the products (name, description, category, store, url, nutrition_grade) into the database.

show_categories : Search the categories registered in the database.

show_products : Search the products registered in the database.

select_by_nutriscore : Search the registered products according to their nutriscore in the database.

proposition : To offer the user an equivalent or better product.

save : Register the proposed product.

show_new_products : Search for products registered by the user.

 




