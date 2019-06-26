# In Class Programming: 4

## Problem Statements:

1. Create Hive Tables and Perform Queries for Use Case based on Petrol Data.
2. Create Hive Tables and Perform Queries for Use Case based on Olympics Data.

## Features:

* Loaded Data into HDFS using Hive Query "LOAD".
![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/6.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/7.PNG)

* Created Table using HQL.

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/2.PNG)

* Extracted data using queries from Petrol Data and Olympics Data.


## Configurations/ steps followed:
1. Opened Hive in the Hue by navigating to clourera>Hue>SQLDatabase>Hive.
2. Created table in the Hive and loaded given patrol, Olympic data using "LOAD" command
3. Written below queries and extracted data from each data set.

### Patrol Data Queries:

1. Total amount  of petrol in volume  sold by every distributor.
2. Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually.
3. Find real life 10 distributor name who sold petrol in the least amount.
4. List all distributors who have this difference, along with the year and the difference which they have in that year.

### Queries:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/Part1Query.png)


### Results:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/Petrol1.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/Petrol2.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/Petrol3.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/Petrol4.png)


### Olympic Data Queries:

1. Total number of medals won by each country in swimming.
2. Number of medals India won year wise.
3. Total number of medals each country won display the name along with total medals.
4. Number of gold medals each country won.
5. Which country got medals for Shooting, year wise classification.

### Queries:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/Part2Query.png)


### Results:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/Olympic1.jpg)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/Olympic2.jpg)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/Olympic3.jpg)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/Olympic4.jpg)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/Olympic5.jpg)


## Bonus Question:
**1. Splitted the Petrol Data into 2 tables**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/3.PNG)

**2.Performed Join Operation on the Data. In order to join I have created unique id for 2 table using "row_number() over()" command.**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/4.PNG)

### Result:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-4/Images/5.PNG)

## My Learning Outcomes

This lesson given me basic idea of Hive, its architecture and how HQL works. Gained hands-on experience in writing queries using HQL.

## Team:

* Dharani Muli
* Chakra Pavan Kumar Kota
* Teja Devarapalli

## Wiki Links:
https://github.com/pavankotas/BigDataProgramming/wiki/ICP4
https://github.com/Tejadevarapalli/bigdataprogramming/wiki/ICP4

## References:
* https://www.ukdataservice.ac.uk/media/604456/hiveworkshoppractical.pdf
* http://www.cloudera.com/videos/introduction_to_hive
* https://acadgild.com/blog/hive-real-life-use-cases
