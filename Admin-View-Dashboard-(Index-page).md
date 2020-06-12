## Table of Contents

1. [Basic Overview](https://github.com/aditya1962/BuyGrand/wiki/Admin-View-Dashboard#user-content-basic-overview)
2. [Data processing architecture](https://github.com/aditya1962/BuyGrand/wiki/Admin-View-Dashboard#user-content-data-processing-overview)
3. [Features](https://github.com/aditya1962/BuyGrand/wiki/Admin-View-Dashboard#user-content-features)
4. [Demos](https://github.com/aditya1962/BuyGrand/wiki/Admin-View-Dashboard#user-content-demos)

### Basic Overview

The dashboard page is used as the homepage for the admin view. The page consists of two sections:
1. **Dashboard section**-
   Dashboard section is used to display stats required for the admin to forecasts the performance of the company.
   Stats displayed as of v1.0.0 include:
     * Number of users
     * Number of sellers
     * Number of items
     * Number of categories
     * Number of subcategories
     * Number of orders
2. **Graphs section** - 
   Graphs section is used to display a ASP.NET Chart (line chart) for sales of the company for the last six months. As of v1.0.0 the number of months to which the sales is displayed is not filterable. 
 
### Data Processing Overview

The data processing workflow for this page is shown in the image below:

![Data Processing Workflow](https://raw.githubusercontent.com/aditya1962/BuyGrand/master/assets/wiki/admin-view/dashboard-data%20processing%20architecture.png)

As shown on page load complete in the index.aspx page in the Admin view the page requests a web service in the ServiceApplication to send data required for the dashboard and the chart. It in turn requests the Read Replica database to send data using stored procedures. The Read Replica database is used since only values are read from the database.
 
### Features

1. View dashboard 
2. View sales in chart

### Demos


