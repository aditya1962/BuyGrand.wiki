## Table of Contents

1. [Basic Overview](https://github.com/aditya1962/BuyGrand/wiki/Seller-View---Add-Product#user-content-basic-overview)
2. [Data processing architecture](https://github.com/aditya1962/BuyGrand/wiki/Seller-View---Add-Product#user-content-data-processing-overview)
3. [Demos](https://github.com/aditya1962/BuyGrand/wiki/Seller-View---Add-Product#user-content-demos)

### Basic Overview

This page serves a seller to add a product to the system. On page load all categories and their respective subcategories are displayed. The seller has the ability to add an image and other attributes of a product and add a product.  

### Data Processing Overview

The data processing workflow for this page is shown in the image below:

![Data Processing Workflow](https://raw.githubusercontent.com/aditya1962/BuyGrand/master/assets/wiki/admin-view/add%20category-data%20processing%20architecture.png)

As shown in the image, on page load a service reference to the AddProduct web service in the ServiceApplicationBuyGrandSeller project is made. With this reference the Seller view can pass data from and to databases. On page load a list of categories and their subcategories are displayed. Then the user has the option for adding a product.  

The BuyGrandSeller database is used as data is only is inserted in this page. 

### Demos


