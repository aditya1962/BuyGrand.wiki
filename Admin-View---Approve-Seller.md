## Table of Contents

1. [Basic Overview](https://github.com/aditya1962/BuyGrand/wiki/Admin-View---Add-Sub-Category#user-content-basic-overview)
2. [States](https://github.com/aditya1962/BuyGrand/wiki/Admin-View---Add-Sub-Category#states)
3. [Data processing architecture](https://github.com/aditya1962/BuyGrand/wiki/Admin-View---Add-Sub-Category#user-content-data-processing-overview)
4. [Features](https://github.com/aditya1962/BuyGrand/wiki/Admin-View---Add-Sub-Category#user-content-features)
5. [Demos](https://github.com/aditya1962/BuyGrand/wiki/Admin-View---Add-Sub-Category#user-content-demos)

### Basic Overview

This page serves the admin to add a sub category to the system. On page load all sub categories for a selected category from a list of categories and their counts are displayed. The admin has the ability to edit and delete a sub category given their correct login credentials. 

### States

The usual data processing overview for other pages is to validate the user before performing an operation. For example, the username and the password of the user is validated before editing a category, before sending an email etc. However, for approving sellers this operation seems redundant. Therefore, state management is used as shown in the following image:

![States](https://raw.githubusercontent.com/aditya1962/BuyGrand/master/assets/wiki/admin-view/states%20for%20approve%20seller.png)

As shown in the image when the page loads initially the application checks whether the admin has validated to approve sellers. If not a validate button is displayed. Upon click of this button a modal is pop up where the username and the password is captured and validated. If the validation is successful, the state is set to validated and the page is reloaded. Upon reload the state is checked and if it is validated then the list of sellers who have not been approved are displayed. If the validation is unsuccessful then an error message is displayed and the state is set to invalidated. 

The state management in this page occurs using enums in .NET. The following snippet shows how the states are stored within the code:

```c#
public partial class ApproveSeller : System.Web.UI.Page
{
       ...
        public enum State
        {
            Validated,
            Unvalidated,
            Invalidated
        }
       ...
}
```

### Data Processing Overview

The data processing workflow for this page is shown in the image below:

![Data Processing Workflow](https://raw.githubusercontent.com/aditya1962/BuyGrand/master/assets/wiki/admin-view/approve-seller-data%20processing%20architecture.png)

As shown in the image, on page pre load state management is used to check whether the admin has validated to perform seller approvals. If validated, a list of sellers is loaded using the ApproveSeller web service in the ServiceApplicationBuyGrandAdmin application. By this way the admin does not require redundant validations at each approval. If it is the initial load a message to validate with a button which pop up a modal with username and password is displayed. At this state the state of the page is set to "unvalidated" On admin input the username and password is validated using the ~/Data/DataAccess.cs functions and the state is either set to "validated" (if correct) or "invalidated" (if incorrect). If "invalidated" an error message is displayed. Else, the page is reloaded. 

AJAX is used to prevent the page from refreshing while repeatedly approving users. This way user experience is maintained and a successful approval message is displayed at every approval. During the process an intermediate code is used to bridge the AJAX request with the ApproveSeller web reference. 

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


