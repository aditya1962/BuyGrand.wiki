## Table of Contents

1. [Basic Overview](https://github.com/aditya1962/BuyGrand/wiki/Admin-View---Add-Sub-Category#user-content-basic-overview)
2. [Data processing architecture](https://github.com/aditya1962/BuyGrand/wiki/Admin-View---Add-Sub-Category#user-content-data-processing-overview)
3. [Features](https://github.com/aditya1962/BuyGrand/wiki/Admin-View---Add-Sub-Category#user-content-features)
4. [Demos](https://github.com/aditya1962/BuyGrand/wiki/Admin-View---Add-Sub-Category#user-content-demos)

### Basic Overview

This page serves the admin to manage sellers in the system. On page load details about sellers such as their username, name, email address, and their country are displayed. The admin has the ability to delete a seller and send an email to them (using smtp) given their correct login credentials. 

### Data Processing Overview

The data processing workflow for this page is shown in the image below:

![Data Processing Workflow](https://raw.githubusercontent.com/aditya1962/BuyGrand/master/assets/wiki/admin-view/add%20sub%20category-data%20processing%20architecture.png)

As shown in the image, on page load complete a service reference to the ManageSeller web service in the ServiceApplication project is made. With this reference the Admin view can pass data from and to databases.

On page load a list of sellers along with their username, name, email address, and their country are displayed in a filter and pagination view. 

Then the admin has the option for deleting a specific seller and send an email to a seller using smtp. Currently, the Gmail email server is used. In the ~/Email.cs file of the application repository all email server configurations are stored. The user can switch to any other server changing these configurations. As in load, on click event of these buttons (Delete and Send Email) the service reference is called which in turn calls stored procedures with required parameters to update the view. 

There are two databases used in this page. The BuyGrandAdminRR (or Read Replica) database is used for only reading data and the other database BuyGrandAdmin is used for all other operations such as inserting, updating and deleting data. 

### Features

1. **Add subcategory -**  As per the database architecture of both Admin databases each subcategory is linked to one category. Therefore, to add a subcategory a category from a list of categories must be chosen. 
2. **View subcategory details -** On page load the following content for each subcategory for a chosen category is loaded in a table. Additionally, pagination is enabled with filters starting from 25 items per page.
      * Category ID 
      * Sub Category Name
      * Number of items for that subcategory
      * Buttons to edit and delete that subcategory 
3. **Edit subcategory -** Given the new subcategory name, login username and login password a subcategory name could be edited
4. **Delete subcategory -** Given the login username and login password a subcategory could be deleted
5. **Search subcategories -** Subcategories for a category could be filtered and searched by choosing a category.


### Demos


