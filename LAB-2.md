# Team ID :  7
* Member 1 : Dharani Muli (class ID:17)
* Member 2 : Chakra Pavan Kumar Kota (class ID:12)
* Member 3 : Teja Devarapalli (class ID:33)


## Introduction
Main aim for this lab assignment is to understand the concepts of SparkDataframes, SparkStreaming and SparkGraphx and implement the techniques on the real time datasets given.

Find our links below:
*  Source Code: [Click Here](https://github.com/DharaniMuli/BigDataProgramming/tree/master/Module_2/LAB-2)
*  Video Link : [Click Here](https://www.youtube.com/watch?v=O_rDdNsNYtU&feature=youtu.be)

# Part-1

## Objective: 

Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark.

## Approach: 

First, take the input as discussed in the use case as "A -> B C D, B -> A C D E, C -> A B D E, D -> A B C E, E -> B C D" Then in map phase find the mutual friends of two people. Group them based on the mutual pair key and finally reduce them to get the mutual friends list.

Create a mapper class as shown in the code snippet below. Each line of the input file is split based on "". Then its length is computed = 2, where the first part is source or base user and the rest of the split is considered as list of friends of the user. Then the keys are prepared as (A,B) or (B,A) based on the integer values of A & B in the input.

Create a reducer class where the data is grouped based on the key values (A,B) or (B,C) and their list of friends as produced. Then finally reduced to find the mutual friends of (A,B).

A main method which acts as a driver to set mapper and reducer class which takes the input and produces the output.


_**Code:**_
![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part1/code.PNG)

_**Output:**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part1/output.png)

# Part-2

## Objective:
* A.) Create  a  Spark  DataFrame  using  one  of  datasets and try  to  use  all  different StructType.

**Image

### B.) Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). Use your innovation to think out of box. 
 

**Query 1:**


**Result 1:**


**Query 2:**


**Result 2:**


**Query 3:**


**Result 3:**


**Query 4:**


**Result 4:**


**Query 5:**


**Result 5:**


**Query 6:**


**Result 6:**


**Query 7:**


**Result 7:**


**Query 8:**


**Result 8:**


**Query 9:**


**Result 9:**


**Query 10:**


**Result 10:**

### C.) Perform any 5 queries in Spark RDD’s and Spark Data Frames. Compare the results

### Spark RDD: Created RDD's and performed 5 queries.

**Query 1:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/RDD/q1.PNG)

**Result 1:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/RDD/r1.PNG)


**Query 2:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/RDD/q2.PNG)

**Result 2:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/RDD/r2.PNG)


**Query 3:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/RDD/q3.PNG)


**Result 3:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/RDD/r3.PNG)


**Query 4:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/RDD/q4.PNG)


**Result 4:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/RDD/r4.PNG)


**Query 5:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/RDD/q5.PNG)


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/RDD/q52.PNG)



**Result 5:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/RDD/r5.PNG)


**Query 6:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/RDD/q6.PNG)


**Result 6:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/RDD/r6.PNG)


### Spark DataFrames: Created Dataframes and performed 5 queries.

**Query 1:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/Dataframes/Q1.PNG)

**Result 1:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/Dataframes/r1.PNG)


**Query 2:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/Dataframes/Q2.PNG)


**Result 2:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/Dataframes/r2.PNG)


**Query 3:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/Dataframes/q3.PNG)


**Result 3:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/Dataframes/r3.PNG)


**Query 4:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/Dataframes/q4.PNG)


**Result 4:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/Dataframes/r4.PNG)


**Query 5:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/Dataframes/q5.PNG)


**Result 5:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/Dataframes/r5.PNG)


**Query 6:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/Dataframes/q6.PNG)


**Result 6:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/Dataframes/r6.PNG)



# Part-3

## Objective:

### Steps Followed
1. Created a new twitter App
2. Generated access token from the newly created app (_As I should not disclose my access to the public I marked it red_)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/accesstoken.PNG)

3. Create "StreamingTweetsClient.py" file and placed my access token into pyspark code.

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/4.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/1.png)



4. Created app host socket connection. Configured IP with the localhost and port number with "9009".

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/5.png)


5. Created a function that takes streaming twitters and extracts the tweets’ text from the whole tweets’ JSON object. After that, it sends every tweet to Spark Streaming instance (will be discussed later) through a TCP connection.
6. Then created spark context and streaming context which will do the transformation on all streams received every two seconds.
7.  Sum all the newly getting values for each hashtag and add them to the total_sum that is the sum across all the batches and save the data into tags_totals RDD.

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/2.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/3.png)


### **Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/6.png)


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part2/7.png)


***

# Part-4

## Objective: Implement Page Ranking algorithm using spark GraphFrames.

### Configurations/ steps followed:
**_`1. Download first 3 packages in jar from below link.`_**

https://spark-packages.org/package/graphframes/graphframes

Now copy and paste it in your spark jar folder.

**_`2.Run below command for Scala`_**

Spark-shell -–packages graphframes:graphframes:0.6.0-spark2.3-s_2.11

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/2.PNG)

_We can get the scala version when we run : spark-shell command_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/6.PNG)


**_`4. I updated my build.sbt file with scala version and graphframes`_**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/7.PNG)

### Steps Followed:
1. Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part4/1.PNG)


1. Created Vertices and Edges by analyzing the given loaded data.

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part4/2.PNG)

1. Implemennted Page Ranking using predefined fucntions available in the Graphframes.

**Input**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part4/4.PNG)

**Output**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/LAB-2/Images/Part4/3.PNG)

### Importance of choosing Graphframes on the given dataset:
It is one of the power techniques in Spark which gives the ranking of each vertices in the graph by determining which vertexes have the most edges.It is a wonderful technique which can be applied on any type of graph with in few steps of code.

## Contributions


## Referenes:
* https://www.toptal.com/apache/apache-spark-streaming-twitter
* https://umkc.app.box.com/s/w3kjvikyxm7nerkp75sdnqfvnj7rhs50
* https://snap.stanford.edu/data/egonets-Facebook.html
* https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv
* https://www.kaggle.com/kemical/kickstarter-projects
* https://www.linkedin.com/pulse/apache-spark-streaming-twitter-python-laurent-weichberger/
* https://github.com/stefanobaghino/spark-twitter-stream-example