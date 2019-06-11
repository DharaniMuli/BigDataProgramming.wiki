# In Class Programming: 3

## Problem Statements:

Create a Map-Reduce Program to perform the task of matrix multiplication.

## Features:

### Matrix Multiplication

**Local Input and Output files:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-3/Images/1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-3/Images/2.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-3/Images/3.PNG)

**Hdfs output files:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-3/Images/5.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-3/Images/4.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-3/Images/6.PNG)


## Configurations/ steps followed:
1. Opened intelliJ in cloud era using command "./idea.sh" by moving into bin folder of the intelliJ.
2. Opened code given by instructor and edited with the my matrix code and performed configuration.

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-3/Images/7.PNG)

3. Updated Pom.xml file with the existing java version in cloudera.
3. Configure .JAR/Artifacts by following below steps:
    a.) Go to to your Project Settings by doing:Ctrl+Shift+Alt+S and click on the Artifacts tab on the side.
    b.) Then click the Green + at the top, and be able to configure the project to build an artifact.
    c.) Then Build > Build Artifacts

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-3/Images/8.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-3/Images/9.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-3/Images/classes.PNG)

4. Created M and N matrix file, pushed data to file and executed the code.

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-3/Images/cmd.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-3/Images/cmd2.PNG)

## My Learning Outcomes

In today's lesson I got the fair idea of how to split given problem into map and reduce program by observing few examples matrix multiplication , BFS and DFS. 

## Team:

* Dharani Muli
* Chakra Pavan Kumar Kota
* Teja Devarapalli

## Wiki Links:
https://github.com/Tejadevarapalli/bigdataprogramming/wiki
https://github.com/pavankotas/BigDataProgramming/wiki

## References:
https://archive.cloudera.com/cdh5/cdh/5/hadoop/hadoop-project-dist/hadoop-hdfs/HDFSCommands.html

https://highlyscalable.wordpress.com/2012/02/01/mapreduce-patterns/