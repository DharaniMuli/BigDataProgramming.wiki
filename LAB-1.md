# Team ID :  7
* Member 1 : Dharani Muli (class ID:17)
* Member 2 : Chakra Pavan Kumar Kota (class ID:12)
* Member 3 : Teja Devarapalli (class ID:32)


## Introduction
Main aim for this lab assignment is to understand the concepts of hadoop - map reduce and also implementing a map reduce algorithm to find the mutual friends, Counting&Summing. The second part deals with queries of Hive and Solr based on a use case and user own data set.

Find our links below:
*  Source Code: [Click Here](https://github.com/DharaniMuli/BigDataProgramming/tree/master/LAB1)
*  Video Link : [Click Here](https://github.com/DharaniMuli/BigDataProgramming/tree/master/LAB1)

# Part-1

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

## Commands:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/3-1.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/3-2.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/4-2.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/4-3.JPG)

## Input:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/4.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/4-1.JPG)

## Output:

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/5.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-1/5-1.JPG)

**Evaluation**
We felt Hadoop map reduce is the best and efficient in identifying mutual friends of two users when their list of friends are grouped together and filtered using reduce operation.


# Part-2

## Objective:
Generate new output file along with word count for each word which is given in the input file.

## Workflow:
1. Written mapper which taked given file as input and generates key values pair with "word" and value "1". Here in this mapper function we use StringTokenizer class to breaks strings into tokens and converting each string into lowercase.
Ex:
Input file Data: Teja Dharani Pavan arefrom Team7.
Mapper function Output(key, value):(Teja,1) (Dharani 1) (Pavan,1) (arefrom,1) (Team7,1)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-2/2.JPG)

2. Reducer will takes the output from the mapper i.e key-value pairs and does the aggregation of the each word and produce separate file for each word along with word count.

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-2/3.JPG)

3. This is the main method which acts as a driver to set mapper and reducer class which takes the input and produces the output.

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-2/1.JPG)

**Commands:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-2/4.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-2/5.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-2/6.JPG)

**Input:**
Given 2 input files with the same data


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-2/7.JPG)

**Output:**
Produced separate files for each word and word as 2 because we have given same words in the both input file. 
Ex: As word "arefrom" existing in 2 input file so the output is arefrom 2.

_Given same file twice as input:_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-2/5.JPG)

_So here is the generated output:_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-2/8.JPG)

**Evaluation:**
Map Reduce is the best technique to solve any kind of problem and aggregations in the distributed environment.

# Part-3

Objectives
a.) Create a Hive Table including Complex Data Typesb.
b.) Use built-in functions in your queries.
c.) Perform 10 intuitive questions in Dataset  

## Approach
* Loaded Data into HDFS using Hive Query "LOAD".

Image

* Created Table using HQL and loaded given data using "LOAD" command

Image

## Queries:

1. Query desc

Image of query

Image of Results

2. Q2
3. Q3
4. 
5. 
6. 
7. 
8. 
9. 
10. 

**Evaluation:**


# Part-4

## Objectives
a.) Create a Solr Collection including our own Field Typesb.
b.) Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). Use  your innovation to think out of box. Implement atleast 5 nested queries among the 10. 
c.) Record the time execution for the queries.

## Approach
* Loaded Data into HDFS using Hive Query "LOAD".

Image

* Created Table using HQL and loaded given data using "LOAD" command

Image

## Queries:

1. Query desc

Image of query

Image of Results

2. Q2
3. Q3
4. 
5. 
6. 
7. 
8. 
9. 
10. 

**Evaluation:**


# Conclusion:


# Contribution:


# References
