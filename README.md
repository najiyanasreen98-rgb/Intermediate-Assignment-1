# Intermediate-Assignment-1
1.Cleaning 
Imported to power query
Used first row as header
Removed duplicates from the order id column
Order id column sorted in the ascending order
Removed the black rows from the second column by filtering
Changed the data type into data for order date column
Cleaned trimmed and capitalized the column Customer name
Null values replaced by "Unknown"
Checked the data type
Cleaned trimmed and capitalized the column Region
Replaced null values by "Unknown" 
Cleaned trimmed and capitalized the column Product
Replaced null values by "Unknown" 
In Quantity column the data type changed to whole numbers 
Changed the data type of the Unit Price column into fixed decimal number 
Calculated the Median
Replaced the null values by the Median
Changed the data type of the Sales column into fixed decimal number
Calculated the Median
Replaced the null values by the Median 
Changed the data type of the Cost column into fixed decimal number
Calculated the Median
Replaced the null values by the Median 
Changed the data type of the Profit column into fixed decimal number
Calculated the Median
Replaced the null values by the Median

2.Visualization
 1. Pie Chart for order distribution across the region
    placed Region in the Legend and Count of Order Id in the values 
    
 2.Column Chart for Top 5 products 
    selected Clustered Column chart and in the X axis placed Products and Y axis placed distinct count of Order Ids
    Applied Top N(5) filter for the Products by applying the by values distinct count of Order Ids
 3.Line chart for Profit Trend over Time
    selected line chart and placed sum of Profit in X axis and Year of Order Date in the Y axis 
    applied some KPIs also and done visual formatting for the charts.


3.DAX Expressions
 1.Created a calculated table by selecting New table and named as "East Region Sales" by 
   East Region Orders = FILTER('sales data IA','sales data IA'[Region]="East")
 2.Created a calculated column named Profit cost difference by 
   Profit Cost Difference = ABS('sales data IA'[Profit]-'sales    data IA'[Cost])
 3.Created a calculated measure for Total Profit = SUM('sales data IA'[Profit]).
  
