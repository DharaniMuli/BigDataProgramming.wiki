**Team ID :  7**
* Member 1 : Dharani Muli (class ID:17)
* Member 2 : Chakra Pavan Kumar Kota (class ID:12)
* Member 3 : Teja Devarapalli (class ID:32)


## Introduction
Main aim for this lab assignment is to understand the concepts of hadoop - map reduce and also implementing a map reduce algorithm to find the mutual friends, Counting&Summing. The second part deals with queries of Hive and Solr based on a use case and user own data set.

Find our links below:
*  Source Code: [Click Here](https://github.com/DharaniMuli/BigDataProgramming/tree/master/LAB1)
*  Video Link : [Click Here](https://github.com/DharaniMuli/BigDataProgramming/tree/master/LAB1)

# Part-1)Find mutual friends in the Facebook 

## Objective:
1. Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop. 

## Approach:
I assume the friends are stored as Person->[List of Friends], our friends list is then:
"A -> B C D, 
 B -> A C D E, 
 C -> A B D E,
 D -> A B C E,
 E -> B C D" 

Then in map phase find the mutual friends of two people, sort and Group them based on the mutual pair key and finally reduce them to get the mutual friends list.

### Workflow:
**Mapper:**
Created mapper class as show in the below image where in each line will be considered as a argument to a mapper. For every friend in the given friends, the map function will generate key-value pair.The key will be a friend and the value will be the list of his/her friends. The key will be sorted so that the friends will be in order, which sends all pairs of friends to go as a input to same reducer.


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/2.JPG)


**Reducer:**

Each line will be passed as an argument to a reducer. The reduce function will simply intersect the lists of values and output the same key with the result of the intersection. For example, reduce((A B) -> (A C D E) (B C D)) will output (A B) : (C D) and means that friends A and B have C and D as common friends.


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/3.JPG)


This is the main method which acts as a driver to set mapper and reducer class which takes the input and produces the output.

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/1.JPG)

**Commands:**
![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/3-1.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/3-2.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/4-2.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/4-3.JPG)

**Input:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/4.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/4-1.JPG)

**Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/5.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/5-1.JPG)

**Evaluation**
We felt Hadoop map reduce is the best and efficient in identifying mutual friends of two users when their list of friends are grouped together and filtered using reduce operation.


# Part-2)Find mutual friends in the Facebook 

## Objective:
1. Implement Counting and Summing algorithm for 

## Approach:


Approch 

## WorkFlow:

flow 


**Commands:**

**Input:**

**Output:**

**Evaluation:**


# 2. No SQL comparison - Cassandra Vs Hbase
Introduction
Consider the use case of Netflix. We create a Netflix users database model in order to find the users based on region, last activity of trial users, find the paid users and their favorite genre to provide recommendations to the user.

Objectives
a)Consider netflix use case and use a simple data set. Describe the use case considered based on your assumptions, report the data set, its fields, datatype etc.

b)Use HBase to implement a Solution for the use case. Report at least 3 queries, their input and output. The query’s relevance towards solving the use case is important.

c)Use Cassandra to implement a Solution for the use case. Report at least 3 queries, their input and output. The query’s relevance towards solving the use case is important.

d)Compare Cassandra and HBase for your use case. Present a table with comparison of your use case being implemented in both NO SQL Systems.

Approach
Cassandra : Create a table in Cassandra to store the data set as shown below.



Hbase : In Hbase as well, create a similar table to process the Netflix users data.



Workflow
**Cassandra Queries : **

Insert data 

Find inactive users 

Find paid users 

Find trial end date of a new user 

HBase Queries :

Find trial users 

Find users who watched a particular movie on netflix 

Find the region and other personal details of user 

Datasets & parameters
The input data set for both cassandra and hbase can be found here (Netflix data)

Evaluation


Conclusion
Cassandra Key characteristics involve High Availability, Minimal administration and No SPoF (Single Point of Failure) other side HBase is good for faster reading and writing the data with linear scalability.

References
https://www.educba.com/hbase-vs-cassandra/
https://www.linkedin.com/pulse/real-comparison-nosql-databases-hbase-cassandra-mongodb-sahu/
http://stevekrenzel.com/finding-friends-with-mapreduce