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


## My Learning Outcomes

Solr is a rich, flexible set of features for search. Today I understood how to query and search the given data.The search result seemed to be very fast due to its indexing mechanism.

## Team:

* Dharani Muli
* Chakra Pavan Kumar Kota
* Teja Devarapalli

## Wiki Links:
* https://github.com/pavankotas/BigDataProgramming/wiki/ICP6
* https://github.com/Tejadevarapalli/bigdataprogramming/wiki/ICP6

## References:
* https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv
* https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv
* http://www.solrtutorial.com/schema-xml.html
* https://www.cloudera.com/documentation/enterprise/5-14-x/topics/search_solrctl_ref.html
* https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html