# In Class Programming: 6

## Problem Statements:

1. Perform the 10 queries in the lucene-solr by uploading data sets given by instrucutor.
2. Use a new dataset or existing dataset, Perform partial match, fuzzy search and proximity search.

### Configurations/ steps followed:
_**1. Do the required below configuration to run the solr**._

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/1.PNG)

_**2. A log file got created "ICP5"**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/2.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/3.PNG)


_**3. Written below quires on the book.csv data**_

1. Fetching all the data

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Q1/1.PNG)

2. searching with game as a word

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Q1/2-1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Q1/2-2.PNG)

3. Search specifically with author under the game search results

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Q1/3.PNG)

4. Search with partial filtering "instock:false"

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Q1/4-1.PNG)

5. Filtering only first 2 rows from the "instock:false" result

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Q1/5.PNG)

6. Descending order

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Q1/6.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Q1/6-1.PNG)


_**3. Written below quires on the film.csv data**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Q2/1.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Q2/2.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Q2/3.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Q2/4.png)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Q2/5.png)

### Written bonus queries on book.csv file:

_**Fuzzy Search : Fuzzy searches discover terms that are similar to a specified term without necessarily being an exact match. To perform a fuzzy search, we use the tilde ~ symbol at the end of a single-word term.**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Credit/Fuzzy.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Credit/Fuzzy1.PNG)

_**2. Proximity Search: A proximity search looks for terms that are within a specific distance from one another. To perform a proximity search, add the tilde character ~ and a numeric value to the end of a search phrase.**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Credit/Prox.PNG)

_**3. WildCard Search: matches zero or more sequential characters.**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Credit/Wild1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Credit/Wild2.PNG)

_**4. Boolean Search: Requires both terms on either side of the Boolean operator to be present for a match.**_

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Credit/bool1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/ICP-6/Images/Credit/Bool2.PNG)


## My Learning Outcomes

Solr is a rich, flexible set of features for search. Today I understood how to query and search the given data.The search result seemed to be very fast due to its indexing mechanism.

## Team:

* Dharani Muli
* Chakra Pavan Kumar Kota
* Teja Devarapalli

## Wiki Links:
* https://github.com/pavankotas/BigDataProgramming/wiki/ICP6
* https://github.com/Tejadevarapalli/bigdataprogramming/wiki/ICP6

## References:
* https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv
* https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv
* http://www.solrtutorial.com/schema-xml.html
* https://www.cloudera.com/documentation/enterprise/5-14-x/topics/search_solrctl_ref.html
* https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html