# In Class Programming 5 for Module_2

## Problem Statements:

1. Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.
2. Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.
3. Bonus: Looking at the word count exampleabove, count the frequency of characters Implement the example using character count in the given input with MapReduce algorithm

### Configurations/ steps followed:
**_`1. Download first 3 packages in jar from below link.`_**

![](https://spark-packages.org/package/graphframes/graphframes)

Now copy and paste it in your spark jar folder.

**_`2.Run below command for Scala`_**

Spark-shell -–packages graphframes:graphframes:0.6.0-spark2.3-s_2.11

image1

image2

**_`2.Run below command for Pyspark`_**


Pyspark --packages  graphframes:graphframes:0.7.0-spark2.4-s_2.11

image 3
image 4


**_`3. I updated my build.sbt file with scala version and graphframes`_**

image 6
_We can get the scala version when we run : spark-shell command_


**_`4. Loaded given data, created dataframes and executed few commands:`_**

## Part-1
_**1. Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.**_


**Code:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Filter.PNG)

**Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/FilterOutput.PNG)


_2. Concatenate chunks into list & convert to DataFrame._


**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Sort.PNG)


**Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SortOutput1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SortOutput2.PNG)


_4.Name Columns._

**Code:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/distinctcode.PNG)

**Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/distinctoutput.PNG)


_**5.Output DataFrame.**_

**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Actions.PNG)


**Output:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/ActionOutput.PNG)

_6. Create vertices._


**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Sort.PNG)


**Output:**

_7.Show some vertices._


**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Sort.PNG)


**Output:**

_8.Show some edges._


**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Sort.PNG)


**Output:**

_9.Vertex in-Degree._


**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Sort.PNG)


**Output:**

_10.Vertex out-Degree._


**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Sort.PNG)


**Output:**

_11.Apply the motif findings._


**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Sort.PNG)


**Output:**



## My Learning Outcomes

I understood hoe spark works. Also learned how write scala program to perform mapreduce functionality. Applied few transformation functions and actions on the given code.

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