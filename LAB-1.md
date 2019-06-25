# Team ID :  7
* Member 1 : Dharani Muli (class ID:17)
* Member 2 : Chakra Pavan Kumar Kota (class ID:12)
* Member 3 : Teja Devarapalli (class ID:33)


## Introduction
Main aim for this lab assignment is to understand the concepts of hadoop - map reduce and also implementing a map reduce algorithm to find the mutual friends, Counting&Summing. The second part deals with queries of Hive and Solr based on a use case and user own data set.

Find our links below:
*  Source Code: [Click Here](https://github.com/DharaniMuli/BigDataProgramming/tree/master/LAB1)
*  Video Link : [Click Here](https://www.youtube.com/watch?v=O_rDdNsNYtU&feature=youtu.be)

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

## Objectives:
1. Create a Hive Table including Complex Data Types.
1. Use built-in functions in your queries.
1. Perform 10 intuitive questions in Dataset.

## Approach
* Created Table using HQL and loaded given data using "LOAD" command

![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP7/images/capture1.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-3/herodata.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-3/heropowerdata.JPG)


* Written 10 queries by analyzing loaded data.

## Queries:

1. Query to incorrect data in the given data set.

**Query** :
_select upper(name) Name,Substr(gender,0,1) Gender,publisher,race from superhero where weight<0 and height<0 and publisher<>'' and gender<>'';_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-3/1.JPG)
2. Query to find null data in race and column created for row number.
**Query**
select distinct row_number() over(partition by race),race,isnotnull(race),initcap(Alignment) from superhero where race<>'-';
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP7/images/Capture.JPG)

3. Query to find the powers of each and individual character. Only a few powers are included out of 168 columns.

**Query** :
_select b.hero_names,concat_ws(' ',cr,dura,stea,fli,aa,ea) powers from_
_(select a.hero_names,nvl(a.cr,'') cr,nvl(a.dura,'') dura_
_,nvl(a.stea,'') stea,nvl(a.fli,'') fli,nvl(a.ea,'') ea,_
_nvl(a.aa,'') aa_
_from (_
_select case _
_when lower(cold_resistance)='True' then 'cold_resistance' end  as cr,_
_case when lower(durability)='True' then 'durability' end as dura,_
_case when lower(stealth)='True' then 'stealth' end as stea,_
_case when lower(flight)='true' then 'flight' end as fli,_
_case when lower(energy_armor)='true' then 'engery_armor' end as ea,_
_case when lower(animal_attributes)='true' then 'animal_attributes' _
_end as aa,hero_names from heropowers) a order by a.hero_names) b _

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-3/3.JPG) 


4. Query to find publisher different characters.

**Query** :
_select publisher,collect_list(name) from superhero  where publisher<>'' group by publisher order by publisher_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-3/4.JPG) 

5. Query to find max and min height in a publisher hero group by their gender and race

**Query** :
_select a.publisher,a.Gender,a.height from (_
_select publisher,Gender,concat(cast(max(height) as string),'H') height from superhero where publisher<>'' and height>0 group by publisher,Gender_
_union all_
_select publisher,Gender,concat(cast(min(height) as string),'S') height from superhero where publisher<>'' and height>0 group by publisher,Gender) a order by a.publisher,a.gender _


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-3/5.JPG) 

6. **Query** :
_select publisher,alignment,count(*) Number from superhero_
_where publisher is not null and alignment<>'-' group by publisher,alignment_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-3/6.JPG) 

7. Query to find the max weight with respect to race partitioned by their gender

**Query** :
_select race,gender,max(weight) maxweight from superhero where race<>'-' and gender<>'-' and weight>0 group by race,gender order by race asc _

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-3/7.JPG) 

8. Query to find the gender count in each race.

**Query** :
_select race,gender,count(*) Total from superhero group by race,gender order by race desc _

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-3/8.JPG) 

9. Query to find heros who are lacking agility and cold resistance by combining given two data sets.

**Query** :
_select s.name,s.gender,s.skin_color,h.agility,h.cold_resistance from superhero s join heropowers h on s.name=h.hero_names where  _
_lower(h.agility)='false' and lower(h.cold_resistance)='false';_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-3/9.JPG) 

10. 

**Query** :

_select publisher, name, race from superhero where publisher like 'DC%' order by 1_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-3/10.JPG) 

# Part-4

## Objectives
a.) Create a Solr Collection including our own Field Types
b.) Perform   10 intuitive questions in   Dataset   (e.g.: pattern recognition,   topic discussion, most important terms, etc.). Use your innovation to think out of the box. Implement at least 5 nested queries among the 10. 
c.) Record the time execution for the queries.

## Approach

* Created table and edited schema in the XML file

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-4/1.JPG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-4/2.JPG)

* Pushed data into the table 

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-4/3.JPG)

Image

## Queries:

1. Query Desc

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-4/4.JPG)

2. Here we are filtering the records based on gender that are male and race: human

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-4/5.JPG)

3. This query has not equal and equal filter. The not equal is of gender male which returns females.

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-4/6.JPG)
4. Here the filtering is done on the heights that are in the range [0-100]

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-4/7.JPG)

5. In the below query OR condition and AND conditions are applied together 

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-4/8.JPG)

6. In this query filtering is applied on gender that are Male and weight in the range [0-100] along with OR condition on comics like Marvel

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-4/9.JPG)

7. Here we just projected the name column of the dataset on top of the conditions

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-4/10.JPG)

8. In this query  we are projecting a set of columns along with condition to filter publisher: Marvel comic

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-4/11.JPG)

9. Here the results are filtered and sorted in asc order after the predicates are applied

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-4/12.JPG)

10. Here the fuzzy search is implemented on the table..

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/LAB1/images/Part-4/13.JPG)


# Conclusion:
This lab exercise gave us solid hands-on experience in working with Mapreduce paradigm, HQL and Solr. We clearly saw the performance improvement in querying when we used Apache Solr. 

Hive QL seemed to be like SQL which is well known language to us. This unleashed the full expressiveness of map reduce tasks in SQL like language.

Map Reduce programming which itself is designed to handled peta byte scale data has been explored as part of this exercise. Though it seemed to be bit tedious when writing map reduce programs at the end it seemed to be fun.

Overall, it was a great learning experience and we were able to put all our effort to achieve the end results.

# Contribution:

In this lab, 3 of us collaborated in a professional way to complete the tasks.
In the initial phase we had an internal meeting to divide the tasks among us and also planned to have followups.
3 of us sat together and discussed the problems and came out with algorithms for the map reduce. With careful observations and considerations we have come up with best of the 3 algorithms.
Map reduce has the contributions from each of us as follows:
Dharani Muli 40%
Teja Devarapalli 30%
pavan Kota 30%
 
HiveQL however has 10 different queries. The task division was done in the following way:
Dharani Muli 30%
Teja Devarapalli 40%
Pavan Kota 30%

Finally, Solr queries was discussed and we came up with 10 different problem statements..
The task division for this was done as follows:
Dharani Muli 30%
Teja Devarapalli 30%
Pavan Kota 40%

We as a team collaborated well in documenting this wiki.  The division for this is done equally. Everyone in the team has 1/3rd contribution to the documentation of wiki.

# References
https://www.kaggle.com/claudiodavi/superhero-set/data
