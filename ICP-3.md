# In Class Programming: 3

## Problem Statements:

Create a Map-Reduce Program to perform the task of matrix multiplication.

## Features:

### 1. Word count

**Input:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-2/Images/wordcountinput.PNG)



**Output:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-2/Images/wordcountoutput.PNG)


**Local Input and Output files:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-2/Images/inputoutputs.PNG)

**Hdfs output files:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-2/Images/hdfswordcount.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-2/Images/hdfsevenoutput.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-2/Images/hdfsoddoutput.PNG)


## Configurations/ steps followed:
1. Opened intelliJ in cloud era using command "./idea.sh" by moving into bin folder of the intelliJ.
2. Opened code given by instructor and edited with the my matrix code.
3. Updated Pom.xml file with the existing java version in cloudera.
3. Configure .JAR/Artifacts by following below steps:
    a.) Go to to your Project Settings by doing:Ctrl+Shift+Alt+S and click on the Artifacts tab on the side.
    b.) Then click the Green + at the top, and be able to configure the project to build an artifact.
    c.) Then Build > Build Artifacts... should not be greyed out and your should be able to build your JAR.
4. Created the file 

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-2/Images/poxupdated.PNG)

5. Created Sample word document as a input file and ran already given code by instructor.
6. Created another package for evenodd and written logic to execute the same.
7. Also created one sample evenodd input file.
8. Pushed the data to Hadoop and executed the code.

## Limitations:
1. Received errors for java version but solved by updating pom.xml file.

## My Learning Outcomes

Today's class helped me to learning writing map-reduce in the java and also learned how to execute java mapreduce code in intelliJ.

## Team:

* Dharani Muli
* Chakra Pavan Kumar Kota
* Teja Devarapalli

## Wiki Links:
https://github.com/Tejadevarapalli/bigdataprogramming/wiki
https://github.com/pavankotas/BigDataProgramming/wiki

## References:
https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html