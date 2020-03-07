# ICP6 Solr & Lucene
## Introduction
Solr is highly reliable, scalable and fault tolerant search and query platform. In this ICP, I created 2 collections by modifying the schema and uploaded the 2 different data-sets, film and book, as well as performed query and search on these data-sets.
### Input & output

Part 1(Film dataset)
* I queried all the movies directed by "Gary Lennon" and only displayed directed_by, genre, name columns of the movie. There was only 1 record that matched the criteria.
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/1.PNG)
* For this query, I have selected genre, name, directed_by where genre contains Action Film and only showed first 5 records. I applied a wild card character (*) here.
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/2.PNG) 
* For this query, I have selected directed_by and genre where genre contains "Action Film". Plus I also added a filter that only displays records that directed_by *Gary*. This show 2 records. One directed by Gary Lennon, other directed by Garry Jones.
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/3_1.PNG)
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/3_2.PNG)
* For this one, I did a fuzzy search. I selected directed_by and genre where directed_by = Gary~. This query produced Garry, hari, marry, gary.
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/4.PNG)
* For this one I did a fuzzy search along with an and operator. I selected directed_by and genre where directed_by = Gary~ and genre contains comedy. I did a raw query on this one `q=directed_by:Gary~&fq=genre:*comedy*&fl=directed_by,genre`
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/11.PNG)


Part 2(Book dataset) 
* For this query, I have done a facet search on genre_s. It gave me the count of fantasy genre records which is 8 and scifi genre records which is 2.
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/6_1.PNG)
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/6_2.PNG)
* I have done a range search on this one. I selected price and name where price is greater than 6.00. then I sorted the result in descending order.
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/7.PNG)
* For this query, I have selected author, inStock and price where author contains "George or "Issac" and also filtered with inStock is equal to true.
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/8.PNG)
* For this query, I have multiple filters. I have selected price, genre_s and inStock where genre_s is equal to fantasy, inStock = true and price is greater than 6.00
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/9.PNG)
* I have performed similar query as the top one but I performed a raw query with this `q=genre_s:fantasy&fq=inStock:true&fq=price:[6.00 TO *]&fl=price,genre_s,inStock`. 
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/10.PNG) 
## Limitation/Issues
While working on this project, Cloudera VM seemed to stop working. All the services like hue, solr, ozzie did not respond. Eventually I had to create a new Cloudera VM instance to complete this project. 
## References
https://lucene.apache.org/solr/guide/6_6/common-query-parameters.html#CommonQueryParameters-ThesortParameter
