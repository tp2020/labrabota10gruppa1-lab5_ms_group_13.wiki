**The Food Ordering Service department owns the information:**

_about Products_: product's code, description, amount in stock, price of one item;

_about manufacturers of current product_: manufacturer's description, product's code;

_about sale of products_: date of operation, operation code (receipt or
sale), amount of products, description;

**The buyer can find out information:** only data - see below for the item,
marked with * (asterisk).

**Necessary to perform:**
1. Create database tables taking into account data integrity constraints.
2. Using the Select statement, output the following information:
- for all products - information about the number of sold and remaining products
one type in descending order of difference;
- for the indicated product - information about the number and cost of products sold
for the specified period;
- for a product purchased the maximum number of times - give all the information about it
and its manufacturer (*);
- by the most popular manufacturer - information about the number of sold
products with his manufacturer (*);
- for each manufacturer - information about the number of sold products with their records and
the amount of money received.
3. Ensure that the Insert, Update, Delete operators update the information in
specified tables.
4. Create a function that prohibits placing information about selling products in
table, if the total number of sold products exceeds the total number
received.
5. Create a function that for the specified period determines the amount received
and sold products for each type. Pass the start date as a parameter
period and the end date of the period. Record the results in a special table.
6. Create a function that, according to the given product's code, displays information about
the results of its sale for the specified period (*).

An image of the main Use-Case Diagram:

<img src="https://d.radikal.ru/d14/2006/bf/28bab6481504.png"
alt="Home Screen"
style="float: left; margin-right: 10px;"
width="1000"/>

## Use Case Scenarious

### Sign in
**Description**

Enter the system with goods for further consideration and purchase (used by users)

**Constraints**

The use case starts when the system user connects to the system, enters his name and password. The system checks the password is correct (A-1). If the password is not correct, the user is prompted to change the password (A-2) or log out (A-3).

**Non-functional constraints**

Are absent

**Exceptions/Variants**
- A-1: Wrong username or password entered.
The user must repeat the entry or complete the use case.
- A-2: if the user has entered the wrong password 3 times, he is prompted to change the password using e-mail.
- A-3: user can log out.

**Pre-conditions**

For any interaction with the system with goods, users must enter it. For this, it is not necessary to have an account created in the system, although it is desirable, for example, to monitor the analytics of the history of your purchases.

**Post-conditions**

If the login is successful, the user gains access to the system.

### Make an order
**Description**

The ability for the user to complete an order in order to purchase a particular product

**Constraints**

The user selects some product of interest to him, can choose how much of this product he wants to order (B-1), and also indicates his contact information for subsequent communication with the operator and filling out the order form.

**Non-functional constraints**
- B-1: Select a specific quantity of goods.
If the user needs more than one product, then he sets a certain amount of product that he needs.

**Exceptions/Variants**

Are absent

**Pre-conditions**

Make an order is the main function that is developed by the system for the user. To make a purchase of a product, the user needs to make this order.

**Post-conditions**

After making an order, it is executed by the operator.

### Deliver an order
**Description**

Deliver an order with certain goods to the user of the system (this function is used by the supplier)

**Constraints**

The delivery man delivers the order to the user in accordance with the information about the user's address issued to him by the special service of the enterprise. After that, he successfully delivers the order if, after arriving at the specified address, the system user was in place (A-1) and took the order (A-2).

**Non-functional constraints**

Are absent

**Exceptions/Variants**
- A-1: The system user is not in place.
If for some reason the user of the system who made the order did not appear at the indicated address, then the supplier should come another time or call his customer to clarify further actions. If the user is unavailable, then you should contact the company.
- A-2: The system user did not accept the order.
If for some reason the user of the system refused to accept the order, the supplier should contact his company to indicate further actions.

**Pre-conditions**

In order for the order to be delivered to the user of the system, it is necessary to make the function of delivery of goods by the supplier to this or that customer.

**Post-conditions**

After a successful operation, the order is delivered to the system user.

### CRUD data about Goods
**Description**

Create / Read / Improve / Delete data on certain goods in the system (the main function of the enterprise)

**Constraints**

One of the following four actions occurs: 1) An enterprise employee creates some information about the product in the database (B-1); 2) An employee of the enterprise reads some information about the product in the database (B-2), if any (A-1); 3) An employee of the enterprise improves, or adds / improves, some information about a particular product (B-3), if any (A-1); 4) An employee of the enterprise may also delete some product information from the database (B-4), if any (A-1).

**Non-functional constraints**
- B-1: Creating product information in a database.
An enterprise employee creates product information in a database.
- B-2: Read product information from the database.
An enterprise employee reads some product information from a database.
- B-3: Improving product information in the database.
An employee of the enterprise improves, or adds / clarifies, some information about the product in the database
- B-4: Removing product information from the database.
An employee of the enterprise is also entitled to delete product information from the database.

**Exceptions/Variants**
- A-1: There is no product information to read / improve / delete.
An enterprise employee must first create information (B-1).

**Pre-conditions**

Any editing of the database with goods is the main work of the enterprise. In order to make or remove some changes in the system, the company needs this function.

**Post-conditions**

The information on the product located in the database of goods is amended.

### Check out an order
**Description**

Place an order for a system user (operator function)

**Constraints**

An operator working for the enterprise processes and issues an order for the user of the system, also helping him to draw up an order form. He also collects all the information about the order, the contact information of the customer, and then transfers it to the supplier.

**Non-functional constraints**

Are absent

**Exceptions/Variants**

Are absent

**Pre-conditions**

As soon as the user of the system completes an order, the operator must process and place this order. For this, the operator will need this feature.

**Post-conditions**

Registration and clarification of the details of the order.