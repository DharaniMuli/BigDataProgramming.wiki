# In Class Programming 5 for Module_2

### Configurations/ steps followed:
**_`1. Download first 3 packages in jar from below link.`_**

https://spark-packages.org/package/graphframes/graphframes

Now copy and paste it in your spark jar folder.

**_`2.Run below command for Scala`_**

Spark-shell -–packages graphframes:graphframes:0.6.0-spark2.3-s_2.11

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/2.PNG)



**_`3.Run below command for Pyspark`_**


Pyspark --packages  graphframes:graphframes:0.7.0-spark2.4-s_2.11

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/3.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/4.PNG)


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/5.PNG)

_We can get the scala version when we run : spark-shell command_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/6.PNG)


**_`4. I updated my build.sbt file with scala version and graphframes`_**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/7.PNG)


**_`5. Loaded given data, created data frames and executed few commands:`_**

## Part-1
_1. Import the data set as a csv file and create data frames directly on import than create graph out of the data frame created._


![](https://github.com/DharaniMuli/BigDataProgramming/blob/master/Module_2/ICP_5/Images/query/5.PNG)


_2. Concatenate chunks into list & convert to DataFrame._

![](https://github.com/DharaniMuli/BigDataProgramming/blob/master/Module_2/ICP_5/Images/query/6.PNG)


_3. Remove Duplicates._

![](https://github.com/DharaniMuli/BigDataProgramming/blob/master/Module_2/ICP_5/Images/query/1.PNG)


_4. Create vertices, Name Columns and Output Dataframes._


![](https://github.com/DharaniMuli/BigDataProgramming/blob/master/Module_2/ICP_5/Images/query/2.PNG)


_5.Vertex in-Degree and out-Degree._

![](https://github.com/DharaniMuli/BigDataProgramming/blob/master/Module_2/ICP_5/Images/query/3.PNG)


_6.Apply the motif findings._

![](https://github.com/DharaniMuli/BigDataProgramming/blob/master/Module_2/ICP_5/Images/query/7.PNG)



_**## Outputs:**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/r1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/r2.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/r3.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/r4.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/indegree.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/outdegree.PNG)


## _**Bonus**_

![](https://github.com/DharaniMuli/BigDataProgramming/blob/master/Module_2/ICP_5/Images/query/4.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/bonus1.PNG)
![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_5/Images/bonus2.PNG)


## My Learning Outcomes

In todays's ICP I learned a new concept "graph frames" in spark. Basic commands on creation of data frames.

## Team:
* Dharani Muli
* Chakra Pavan Kumar Kota
* Teja Devarapalli

## Wiki Links:
* https://github.com/pavankotas/BigDataProgramming/wiki/Module2_Icp5
* https://github.com/Tejadevarapalli/bigdataprogramming/wiki/Module2_ICP5

## References:
* https://umkc.app.box.com/s/1drojp9ndqhlpee0gdvuvwuygk8phdyb
* https://spark.apache.org/docs/latest/graphx-programming-guide.html
*http://www.sparktutorials.net/Analyzing+Flight+Data%3A+A+Gentle+Introduction+to+GraphX+in+Sparkhttp://www.sparktutorials.net/Analyzing+Flight+Data%3A+A+Gentle+Introduction+to+GraphX+in+Spark
* https://mapr.com/blog/how-get-started-using-apache-spark-graphx-scala/
* https://www.edureka.co/blog/spark-graphx/
* https://graphframes.github.io/user-guide.html
* https://databricks.com/blog/2016/03/03/introducing-graphframes.html
* https://spark-packages.org/package/graphframes/graphframes