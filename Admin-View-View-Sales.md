## Table of Contents

1. [Basic Overview](https://github.com/aditya1962/BuyGrand/wiki/Admin-View-Manage-Seller#user-content-basic-overview)
2. [Data processing architecture](https://github.com/aditya1962/BuyGrand/wiki/Admin-View-Manage-Seller#user-content-data-processing-overview)
3. [Features](https://github.com/aditya1962/BuyGrand/wiki/Admin-View-Manage-Seller#user-content-features)
4. [Demos](https://github.com/aditya1962/BuyGrand/wiki/Admin-View-Manage-Seller#user-content-demos)

### Basic Overview

This page serves the admin to view sales in the system. The admin has the ability to view sales as a RDLC report given the start date and end date of sales. 

### Data Processing Overview

The data processing workflow for this page is shown in the image below:

![Data Processing Workflow](https://raw.githubusercontent.com/aditya1962/BuyGrand/master/assets/wiki/admin-view/manage-seller-data%20processing%20architecture.png)

As shown in the image, on click of View button the start date and end date provided by the user is used to call the View Sales web service in the ServiceApplicationBuyGrandAdmin. 

The BuyGrandAdminRR (or Read Replica) database is used as only data is read during generation of the report. 

### Features

1. **View sellers details -** On page load the following content for each seller is loaded in a table. Additionally, pagination is enabled with filters starting from 25 items per page.
      * Username
      * Name
      * Email address
      * Country
      * Buttons to delete the seller and send an email to the seller
2. **Delete seller -** Given the login username and login password a seller could be deleted
5. **Send email -** An email could be sent to a seller with a message and subject 


### Demos


