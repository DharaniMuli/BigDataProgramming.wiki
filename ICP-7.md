# In Class Programming: 7

## Problem Statements:

Use the datasets provided to you in class and create a KEYSPACE with the name “test” or use appropriate KEYSPACE according to your choice and Perform queries.

### Configurations/ steps followed:
_**1.Before installing Cassandra, we should make sure that we have JDK, python(2.7 version) installed**._

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/1.PNG)


_**2. Download then place the Cassandra in the C folder and install the same**_

Download link : http://www.apache.org/dyn/closer.lua/cassandra/3.11.4/apache-cassandra-3.11.4-bin.tar.gz

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/1.1.PNG)

Set the path:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/1.2.PNG)


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/1.3.PNG)

_**3. Open Command prompt as a admin and navigate to specific path of Cassandra and run the bath file to start the server**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/2.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/2.1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/2.2.PNG)

_**4. Open another Command prompt as a admin and run command "cqlsh" to open cqlsh command**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/3.PNG)

_**5. Now created keyspace, use keyspace and create table name "employee"**_


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/createkeysapce.PNG)



![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/use.PNG)


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/create.PNG)

_**6. Loaded the given data into created table**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/copy.PNG)


_**7.  Performed different queries on the loaded data**_

**Query1**: Displaying all the data

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/select.PNG)


**Query2**:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/Q2.PNG)


**Query3**:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/Q3.PNG)

**Query4**:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/Q4.PNG)

**Query5**:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/Q5.PNG)

**Query6**:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/Q6.PNG)


## Bonus:

_1. Write a query that displays enames with first letter capitalized and all other letters in lowercase and length of enames whose enames start with J, A or N._

To perform this I have written userdefined function in java programming language. Inorder to execute userdefined function we should make "enable_user_defined_functions: true" in he Cassandra configuration file.

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/config.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/extracredit/userdefined.PNG)

_2. Import any data from the given data set and apply the commands given_

1. Performed Update data

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/updatedtabledata.PNG)


2. Drop table column

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/extracredit/drop.PNG)

3. Alter keyspace properties

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/extracredit/Keyspace1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/extracredit/alterkeyspace.PNG)


5. Drop keyspace

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-7/extracredit/dropkeyspace.PNG)

## My Learning Outcomes

I learned how to perform queries usind Cassandra query language (DDL, DML, CQL clauses) and also userdefined function.

## Team:

* Dharani Muli
* Chakra Pavan Kumar Kota
* Teja Devarapalli

## Wiki Links:
* https://github.com/pavankotas/BigDataProgramming/wiki/ICP7
* https://github.com/Tejadevarapalli/bigdataprogramming/wiki/ICP7

## References:
* http://www.apache.org/dyn/closer.lua/cassandra/3.11.4/apache-cassandra-3.11.4-bin.tar.gz