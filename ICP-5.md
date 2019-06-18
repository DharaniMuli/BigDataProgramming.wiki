# In Class Programming: 5

## Problem Statements:

1. Use Sqoop to import and export mySQL Tables to HDFS.
2. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases.
3. Perform three queries from databases.

## Part-1:
### Configurations/ steps followed:
1. Opened Sql command line using command "mysql-u root -p" and it will ask for password and the password is  "cloudera"
2. Created Database "ICP5" .
3. Now created table name "BigDataClass" and inserted 3 rows.
4. Now using below import command of sqoop, I imported Data into Hadoop.
5. Table data got saved in the Hadoop.
6. Now truncated the same table so that I can export the same data again back to same table from hadoop using sqoop export command.
7. Now we can view the table which is exported using sqoop.


## Part-2:
### Configurations/ steps followed:
1. Opened sql command line using command "mysql-u root -p" and it will ask for password and the password is  "cloudera"
2. Created Database "ICP5" .
3. Now created another table name "BigDataClass2" and inserted 3 rows.
4. Now using below import command of sqoop, I imported Data into Hive.
5. Table data got saved in the Hive.
6. Now truncated the same table so that I can export the same data again back to same table from Hive using sqoop export command.
7. Now we can view the table which is exported using sqoop.

## Part-3

## My Learning Outcomes
I got the brief of sqoop and During this ICP exercise I understood how to import and export from external structured databases into HDFS or related data stores like Hive.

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