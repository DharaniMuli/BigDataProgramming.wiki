# In Class Programming 2 for Module_2

## Problem Statements:

1. Merge Sort AlgorithmMerge Sort is a Divide and Conquer algorithm. It divides input array in two halves, calls itself for the two halves and then merges the two sorted halves. The merge () function is used for merging two halves. The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one. Create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark.
2. Implement Breadth First Search in Graph using Map Reducein Apache Spark.

### Configurations/ steps followed:
**_`1. Should make sure spark and intelliJ is installed into system.`_**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SparkInstalled.PNG)

**_`2.Also should make sure scala is marked while installing intelij, if you missed it they we can install it by navigating to File-> Settings->Plugins-> , now install scala. and then also set up SDK.`_**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/ScalaConfig.PNG)


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/ScalaSDK.PNG)


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/ScalaSDK1.PNG)



**_`3. Should download winutils and past under bin folder, also set environmental variables for the same`_**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/WinUtils1.PNG)


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/WinUtils2.PNG)


**_`4. Make sure we have entries like this in SBT file:`_**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SBT.PNG)

Then make sure IntelliJ knows about these libraries by either enabling "auto-import" or doing it manually by clicking the refresh-looking button on the SBT panel.

**_`5. Implemented Merge Sort, BFS and DFS`_**

## Part-1: Implemented Merge Sort

1. Initially configured sparkcontext
2. Created rdd 
3. Created user defined function and called using .map transformation.

**Code:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Filter.PNG)

**Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/FilterOutput.PNG)


## Part-2 : Implemented Breadth First search

**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SSCode.PNG)

**Output:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SS1.PNG)


**_Bonus: _**
Implemented Depth First Search

**Code:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/BonusCode.PNG)


**Output:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/BonusOutput1.PNG)


## My Learning Outcomes

From this lab I have learnt how to program advanced concepts in the spark using scala language. Invoking UDFs from RDD spark context is another thing that I have learnt.

## Team:

* Dharani Muli
* Chakra Pavan Kumar Kota
* Teja Devarapalli

## Wiki Links:
* https://github.com/pavankotas/BigDataProgramming/wiki/ICP7
* https://github.com/Tejadevarapalli/bigdataprogramming/wiki/Module2-ICP1

## References:
* https://stdatalabs.com/2017/02/mapreduce-vs-spark-secondary-sor/
* https://www.quora.com/What-is-secondary-sort-in-Hadoop-and-how-does-it-work
* https://www.oreilly.com/library/view/data-algorithms/9781491906170/ch01.html
* http://spark.apache.org/downloads.html
* http://public-repo-1.hortonworks.com/hdp-win-alpha/winutils.exe