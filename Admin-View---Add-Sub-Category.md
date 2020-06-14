## Table of Contents

1. [Basic Overview](https://github.com/aditya1962/BuyGrand/wiki/Admin-View---Add-Category#user-content-basic-overview)
2. [Data processing architecture](https://github.com/aditya1962/BuyGrand/wiki/Admin-View---Add-Category#user-content-data-processing-overview)
3. [Features](https://github.com/aditya1962/BuyGrand/wiki/Admin-View---Add-Category#user-content-features)
4. [Demos](https://github.com/aditya1962/BuyGrand/wiki/Admin-View---Add-Category#user-content-demos)

### Basic Overview

This page serves the admin to add a sub category to the system. On page load all sub categories for a selected category from a list of categories and their counts are displayed. The admin has the ability to edit and delete a sub category given their correct login credentials. 

### Data Processing Overview

The data processing workflow for this page is shown in the image below:

![Data Processing Workflow](https://raw.githubusercontent.com/aditya1962/BuyGrand/master/assets/wiki/admin-view/add%20category-data%20processing%20architecture.png)

As shown in the image, on page load a service reference to the Subcategories web service in the ServiceApplication project is made. With this reference the Admin view can pass data from and to databases.

On page load a list of categories are displayed from a drop down list. Then the admin can type a subcategory name and add that to the system.

Additionally, on page load a list of subcategories for a chosen category (from a list of categories) and their key details are loaded in a filter and pagination view. The admin can view subcategories for other categories by selecting that category and filtering the results. 

Then the admin has the option for editing and deleting a specific sub category. As in load, on click event of these buttons (Edit and Delete) the service reference is called which in turn calls stored procedures with required parameters to update the view. 

There are two databases used in this page. The BuyGrandAdminRR (or Read Replica) database is used for only reading data and the other database BuyGrandAdmin is used for all other operations such as inserting, updating and deleting data. 

### Features

1. **Add category -**  As per the database architecture of both Admin databases each category is linked to one or more subcategories. Therefore, to add a category a subcategory must be added. 
2. **View category details -** On page load the following content for each category is loaded in a table. Additionally, pagination is enabled with filters starting from 25 items per page.
      * Category Name
      * Number of subcategories
      * Number of items for that category
      * Buttons to edit and delete that category and to view list of subcategories for that category
3. **Edit category -** Given the new category name, login username and login password a category name could be edited
4. **Delete category -** Given the login username and login password a category could be deleted
5. **View subcategories -** Subcategories for a category could be viewed as a list loaded using AJAX requests to a middle .NET script which in turn retrieves data using the Category web service.


### Demos


