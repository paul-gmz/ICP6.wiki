# ICP6 Solr & Lucene
## Introduction
Solr is highly reliable, scalable and fault tolerant search and query platform. In this ICP, I created 2 collections by modifying the schema and uploaded the 2 different data-sets, film and book as well as performed query and search on these data-sets.
### Input & output

Part 1(Film dataset)
* I queried all the movies directed by "Gary Lennon" and only displayed directed_by, genre, name columns of the movie. Only 1 result came up.
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/1.PNG)
* For this query, I have selected genre, name, directed_by where genre contains Action Film and only showed first 5 records. I applied a wild card character (*) here.
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/2.PNG) 
* For this query, I have selected directed_by and genre where genre contains "Action Film". Plus I also added a filter that only displays records that directed_by *Gary*. This show 2 records. One directed by Gary Lennon, other directed by Garry Jones.
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/3_1.PNG)
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/3_2.PNG)
* For this one, I did a fuzzy search. I selected directed_by and genre where directed_by = Gary~. This gave me Garry, hari, marry, gary.
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/4.PNG)
* For this one I did a fuzzy search along with an and operator. I selected directed_by and genre where directed_by = Gary~ and genre contains comedy.
![](https://github.com/paul-gmz/ICP6/blob/master/documentation/5.PNG) 
## Limitation/Issues
## References

