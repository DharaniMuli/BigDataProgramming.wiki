# In Class Programming: 6

## Problem Statements:

1. Perform the 10 queries in the lucene-solr by uploading data sets given by instrucutor.
2. Use a new dataset or existing dataset, Perform partial match, fuzzy search and proximity search.

## Part-1:
### Configurations/ steps followed:
_**1. Do the required below configuration to run the solr**._

1

_****2. A log file got created "ICP5"****_

2

3


_**3. Written below quires on the book.csv data**_

1. Fetching all the data

1

2. searching with game as a word

2-1

2-2

3. Search specifically with author under the game search results

3

4. Search with partial filtering "instock:false"

4
5. Filtering only first 2 rows from the "instock:false" result

5

6. Descending order

6

7. 


_**3. Written below quires on the film.csv data**_



### Written bonus queries on book.csv file:

_**Fuzzy Search : Fuzzy searches discover terms that are similar to a specified term without necessarily being an exact match. To perform a fuzzy search, we use the tilde ~ symbol at the end of a single-word term. **_

image 1

_**2. Proximity Search: A proximity search looks for terms that are within a specific distance from one another. To perform a proximity search, add the tilde character ~ and a numeric value to the end of a search phrase.**_

image2

_**3. WildCard Search: matches zero or more sequential characters.**_

image3

_**4. Boolean Search: Requires both terms on either side of the Boolean operator to be present for a match.**_

images


## My Learning Outcomes
What is sqoop and how it works.During this ICP exercise I understood how to import and export from external structured databases into HDFS or related data stores like Hive.

## Team:

* Dharani Muli
* Chakra Pavan Kumar Kota
* Teja Devarapalli

## Wiki Links:
https://github.com/pavankotas/BigDataProgramming/wiki/ICP5
https://github.com/Tejadevarapalli/bigdataprogramming/wiki/ICP5

## References:
* http://sqoop.apache.org/
* https://www.tutorialspoint.com/sqoop/index.htm
* https://hortonworks.com/apache/sqoop/#section_1
* https://www.tutorialspoint.com/sqoop/sqoop_installation.htm