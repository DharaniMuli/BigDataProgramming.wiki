# In Class Programming: 5

## Problem Statements:

1. Use Sqoop to import and export mySQL Tables to HDFS.
2. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases.
3. Perform three queries from databases.

## Part-1:
### Configurations/ steps followed:
_**1. Opened Sql command line using command "mysql-u root -p" and it will ask for password and the password is  "cloudera"**._

_****2. Created Database "ICP5"****_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-1/1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-1/2.PNG)


_**3. Now created table name "BigDataClass" and inserted 3 rows.**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-1/3.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-1/4.PNG)

_**4. Now using below import command of sqoop, I imported Data into Hadoop.**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-1/5.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-1/6.PNG)

_**5. Table data got saved in the Hadoop.**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-1/7.PNG)

_**6. Now truncated the same table so that I can export the same data again back to same table from hadoop using sqoop export command.**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-1/8.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-1/9.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-1/10.PNG)

_**7. Now we can view the table which is exported using sqoop.**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-1/11.PNG)


## Part-2:
### Configurations/ steps followed:
_**1. Opened sql command line using command "mysql-u root -p" and it will ask for password and the password is  "cloudera"**_

_**2. Created Database "ICP5" .**_

_**3. Now created another table name "BigDataClass2" and inserted 3 rows.**_

_**4. Now using below import command of sqoop, I imported Data into Hive.**_

_**5. Table data got saved in the Hive.**_

_**6. Now truncated the same table so that I can export the same data again back to same table from Hive using sqoop export command.**_

_**7. Now we can view the table which is exported using sqoop.**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-2/1.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-2/2.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-2/3.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-2/4.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-2/5.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-2/6.png)

## Part-3

_**1. From the dataset provided I have used the shakespeare dataset for querying**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-3/1.png)

_**2. Created tables that loads the dataset and saves the content as words.**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-3/2.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-3/3.png)

_**3. I have used the compute statistics functionality provided in hive. This will return the word_count table stats.**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-3/4.png)

_**4. A pattern match is applied to the "word_Count" table using HQL.**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-5/Images/part-3/6.png)


## My Learning Outcomes
What is sqoop and how it works.During this ICP exercise I understood how to import and export from external structured databases into HDFS or related data stores like Hive.

## Team:

* Dharani Muli
* Chakra Pavan Kumar Kota
* Teja Devarapalli

## Wiki Links:
https://github.com/pavankotas/BigDataProgramming/wiki/ICP5
https://github.com/Tejadevarapalli/bigdataprogramming/wiki/ICP5

## References:
* http://sqoop.apache.org/
* https://www.tutorialspoint.com/sqoop/index.htm
* https://hortonworks.com/apache/sqoop/#section_1
* https://www.tutorialspoint.com/sqoop/sqoop_installation.htm