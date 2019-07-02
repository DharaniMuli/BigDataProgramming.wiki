# In Class Programming for Module2: 1

## Problem Statements:

1. Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.
2. Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.
3. Bonus: Looking at the word count exampleabove, count the frequency of characters Implement the example using character count in the given input with MapReduce algorithm

### Configurations/ steps followed:
_**1. Should make sure spark and intelliJ is installed into system.


_**2. Should download winutils and past under bin folder, also set environmental variables for the same

_**3. Make sure we have entries like this in SBT file:

scalaVersion := "2.11.8" //it should be spark version installed in your system
libraryDependencies ++= Seq(
  "org.apache.spark" %% "spark-core" % "2.1.0", 
  "org.apache.spark" %% "spark-sql" % "2.1.0" 
)
Then make sure IntelliJ knows about these libraries by either enabling "auto-import" or doing it manually by clicking the refresh-looking button on the SBT panel.

_**4. Implemented WordCount and InverstedWordCount code base.

## Part-1
_**1. Performed below transformations.

_1. Filter:  filter is kind of a where clause in a SQL statement._

**Input:**

**Code:**

**Output:**

_2. Sorting:  SortBy is same as sortBy clause in a SQL statement which sort the order wither ascending or descending order._

**Input:**

**Code:**

**Output:**

_3. Distinct:  distinct is same as distinct clause in a SQL statement which provides distinct output from the given input._

**Input:**

**Code:**

**Output:**


_**5. Performed below Scala Actions.

_1. Count._

**Input:**

**Code:**

**Output:**


_2. Take._

**Input:**

**Code:**

**Output:**


## Bonus: Looking at the word count exampleabove, count the frequency of characters Implement the example using character count in the given input with MapReduce algorithm

**Input:**

**Code:**

**Output:**


## My Learning Outcomes

I understood hoe spark works. Also learned how write scala program to perform mapreduce functionality. Applied few transformation functions and actions on the given code.
## Team:

* Dharani Muli
* Chakra Pavan Kumar Kota
* Teja Devarapalli

## Wiki Links:
* https://github.com/pavankotas/BigDataProgramming/wiki/ICP7
* https://github.com/Tejadevarapalli/bigdataprogramming/wiki/ICP7

## References:
* https://stdatalabs.com/2017/02/mapreduce-vs-spark-secondary-sor/
* https://www.quora.com/What-is-secondary-sort-in-Hadoop-and-how-does-it-work
* https://www.oreilly.com/library/view/data-algorithms/9781491906170/ch01.html
* http://spark.apache.org/downloads.html
* http://public-repo-1.hortonworks.com/hdp-win-alpha/winutils.exe


