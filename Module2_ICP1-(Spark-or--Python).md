# In Class Programming 1 for Module_2

## Problem Statements:

1. Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.
2. Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.
3. Bonus: Looking at the word count exampleabove, count the frequency of characters Implement the example using character count in the given input with MapReduce algorithm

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

**_`5. Implemented WordCount and InverstedWordCount code base.`_**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/WordOutput1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/WordOutput2.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/inverstedinput.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Inverstedoutput1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Inverstedoutput2.PNG)


## Part-1
_**1. Performed below transformations.**_

_1. Filter:  filter is kind of a where clause in a SQL statement._

**Input:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Input1.PNG)


**Code:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Filter.PNG)

**Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/FilterOutput.PNG)


_2. Sorting:  SortBy is same as sortBy clause in a SQL statement which sort the order wither ascending or descending order._

**Input:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Input1.PNG)


**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Sort.PNG)


**Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SortOutput1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SortOutput2.PNG)


_3. Distinct:  distinct is same as distinct clause in a SQL statement which provides distinct output from the given input._

**Input:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Input1.PNG)


**Code:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/distinctcode.PNG)

**Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/distinctoutput.PNG)


_**2. Performed below Scala Actions.**_

_1. Count._

**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Actions.PNG)


**Output:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/ActionOutput.PNG)



_2. Take._


**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/takecode.PNG)


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/takecode1.PNG)


**Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/takeoutput.PNG)


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/takeoutput1.PNG)


## Part-2

**Input:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SSInput.PNG)


**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SSCode.PNG)

**Output:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SS1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SS2.PNG)

**Please find the video for part-2 explanation:** 
[Click Here for video](https://github.com/DharaniMuli/BigDataProgramming/tree/master/LAB1)


**_Bonus: _**
Looking at the word count exampleabove, count the frequency of characters Implement the example using character count in the given input with MapReduce algorithm

**Code:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/BonusCode.PNG)


**Output:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/BonusOutput1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/BonusOutput2.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/BonusOutput3.PNG)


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


