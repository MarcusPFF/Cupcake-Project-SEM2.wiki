Welcome to the Cupcake-Project-SEM2 wiki!

Here you can learn about our ER Diagram and our Domain model and SQL inserts for the DB

# SQL INSERTS
Remember to insert this the sql query (src/main/resources/sql/sqlquery) in your database after cloning. Also run the insert to get the right data (src/main/resources/sql/inserts)

# ER Diagram

All parts of our ERD follow the Third Normal Form, except for the total_price field in the customer_order_history table. Technically, total_price could have been placed in a separate table, since it should only depend on the combination of bottom_id and topping_id from the cupcake_bottoms and cupcake_toppings tables.

However, after discussions with our supervisor and among ourselves, we agreed that it was more practical to keep it as is. This decision made it significantly easier to work with price calculations and improved the efficiency of retrieving total prices for orders.
![image](https://github.com/user-attachments/assets/5fe277e3-1a47-4c11-af4d-bc3162b5dc26)

# Domain model
![image](https://github.com/user-attachments/assets/8044bd97-7df4-44e6-8019-49590d9b52fc)
