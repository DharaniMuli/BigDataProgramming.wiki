# In Class Programming 5 for Module_2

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
_**1. Import the data set as a csv file and create data frames directly on import than create graph out of the data frame created.**_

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

In todays's ICP I learned a new concept "graphframes" in spark. Basic commands on creation of data frames.

## Team:

* Dharani Muli
* Chakra Pavan Kumar Kota
* Teja Devarapalli

## Wiki Links:
* https://github.com/pavankotas/BigDataProgramming/wiki/ICP7
* https://github.com/Tejadevarapalli/bigdataprogramming/wiki/Module2-ICP1

## References:
* https://umkc.app.box.com/s/1drojp9ndqhlpee0gdvuvwuygk8phdyb
* https://spark.apache.org/docs/latest/graphx-programming-guide.html
*http://www.sparktutorials.net/Analyzing+Flight+Data%3A+A+Gentle+Introduction+to+GraphX+in+Sparkhttp://www.sparktutorials.net/Analyzing+Flight+Data%3A+A+Gentle+Introduction+to+GraphX+in+Spark
* https://mapr.com/blog/how-get-started-using-apache-spark-graphx-scala/
* https://www.edureka.co/blog/spark-graphx/
* https://graphframes.github.io/user-guide.html
* https://databricks.com/blog/2016/03/03/introducing-graphframes.html
* https://spark-packages.org/package/graphframes/graphframes