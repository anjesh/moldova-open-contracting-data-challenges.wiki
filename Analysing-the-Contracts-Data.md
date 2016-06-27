### Solution to Analysing the Contracts Data

##### 1. Find the contractor who has been awarded the highest contract value till date as per data.

Go to "amount" column and click "Sort" to list the contracts in descending order

![image](https://cloud.githubusercontent.com/assets/120488/16364098/fa405cee-3be7-11e6-9372-7ce32e166e2e.png)

Look for the contractor name in the first column once sorted. 

> Top Contractor: DITA ESTFARM S.R.L.

-------

##### 2. Which agency procured that particular goods/services from the above contractor?

Look for the procuring agency name in the first column

> Procuring Agency: Agentia Medicamentului şi Dispozitivelor Medicale

-------

##### 3. What is the total number and value of contracts that the above agency has awarded till date?

Enable filter by clicking "Filter" option

![image](https://cloud.githubusercontent.com/assets/120488/16364110/5009add8-3be8-11e6-8952-1483e05d4fcd.png)

Once the filter option is enabled (once you see the arrow dropdown in the headings), click on that arrow dropdown and search for the agency name. Only the contracts from that agency will be listed. 

![image](https://cloud.githubusercontent.com/assets/120488/16364123/aea8be7e-3be8-11e6-8146-b0fa35d7aab3.png)

After filtering the results, select the filtered results and copy/paste into new sheet.

![image](https://cloud.githubusercontent.com/assets/120488/16364152/2d3f3646-3be9-11e6-9012-dd49f7302b7d.png)

![image](https://cloud.githubusercontent.com/assets/120488/16364159/53c88808-3be9-11e6-818e-963669ec273a.png)

Write the sum formula in the amount column at the end of the data rows.

![image](https://cloud.githubusercontent.com/assets/120488/16364238/ecd89c26-3bea-11e6-8f53-4ac93adc387f.png)

> Total Number of Contracts: 803

> Total Contracts value:  1,704,959,537.29 

-------

##### 4. How many unique contractors have been awarded by the above agency till date?

Select all the data rows and click "Pivot table"

![image](https://cloud.githubusercontent.com/assets/120488/16364226/bfd0de14-3bea-11e6-9ec1-5802ae14baf6.png)

Remove all the items from the "PivotTable Builder" boxes if any.

![image](https://cloud.githubusercontent.com/assets/120488/16364277/9fed672e-3beb-11e6-8a60-515c068b90c6.png)

Move "contractor" to the "Row Labels" box and "title" to the "Values" box

![image](https://cloud.githubusercontent.com/assets/120488/16364284/d55004ee-3beb-11e6-83a3-ef98013c0223.png)

Now move "amount" to the "Values" box again.

![image](https://cloud.githubusercontent.com/assets/120488/16364290/00242254-3bec-11e6-9d8b-391cc45bc75b.png)

Count the unique contractors under the contractors listing in the pivot table result.

> Total number of unique Contracts: 93

-------

##### 5. What % of the total contract value has been awarded to the top contractor by that agency till date?

Copy the data part from the pivot table to the new sheet.

![image](https://cloud.githubusercontent.com/assets/120488/16364350/ba644f62-3bed-11e6-844b-f709650bbfaa.png)

Sort the amount column in descending order.

![image](https://cloud.githubusercontent.com/assets/120488/16364321/f73fbf9e-3bec-11e6-9cc5-cedb066c02e7.png)

Find the sum of amounts in the amount column.

![image](https://cloud.githubusercontent.com/assets/120488/16364326/2381b5a8-3bed-11e6-8ca5-0001255cfbad.png)

Find the % of the top contractor by dividing the contractor amount from the total contract amount for that particular agency. 

![image](https://cloud.githubusercontent.com/assets/120488/16364328/4319ca40-3bed-11e6-9d40-dfc7852f06c0.png)

> % of total contract value for top Contractor: 51%

-------

##### 6. Find the share of all the contractors for that agency in terms of contract value.

You may use the formula for calculating percentage for each data rows - this will be time consuming. To drag the formula, you need to use $ to make the absolute reference.

![image](https://cloud.githubusercontent.com/assets/120488/16364340/9137e216-3bed-11e6-9864-11bdb000bf9e.png)

Now drag the formula, you will see that the % are being calculated for all the data rows. 

![image](https://cloud.githubusercontent.com/assets/120488/16364341/9e7a41c6-3bed-11e6-9cc2-8c74882483a9.png)

Copy the "contractor" and "amount" columns only in a new sheet to create the pie chart.

![image](https://cloud.githubusercontent.com/assets/120488/16364355/e0a2d3ec-3bed-11e6-99d4-ced63141f76e.png)

Go to "Charts>Pie" and select pie chart.

![image](https://cloud.githubusercontent.com/assets/120488/16364363/06bec13a-3bee-11e6-9dbd-762b765e0543.png)

You will see that the pie chart is created for the given set of data, that shows the share of individual contractors over the total contract value. 

![image](https://cloud.githubusercontent.com/assets/120488/16364370/19716558-3bee-11e6-9db2-d19a4302c8cf.png)


##### 7. Find the top contractors for all the available contract start years for the above agency 

Go to new column say "P" and add the following formula `=LEFT(M2,4)` to extract the year part of the contract start date.

![image](https://cloud.githubusercontent.com/assets/120488/16372647/56dee772-3c56-11e6-8ce7-5fd157a97415.png)

Drag the formula for all the rows to get the contract start years for all the given contracts.

![image](https://cloud.githubusercontent.com/assets/120488/16372684/8edaa4c2-3c56-11e6-9706-1cf502f3abef.png)

Create Pivot table and add the fields in boxes as shown below.

![image](https://cloud.githubusercontent.com/assets/120488/16373379/99f66d24-3c5a-11e6-901c-79ae0408a10f.png)

Now you may sort the tablular data for each year and see which is the top contractor in each of those years. 
