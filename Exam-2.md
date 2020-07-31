# Spark - Project

### Name : Sowmya Reddy Katukuri
### Class ID : 2 

### Team - 2
### Other Team Members :  
### Pranathi Nalluri ( Wiki link : https://github.com/Pranathi-07/BDP-ICP1/wiki/Exam2 )
### Ravindra Reddy Chennapareddy  (Wiki link : https://github.com/chravi414/BDP/wiki/Exam-2 )
### Anmisha Brahmadevara  ( Wiki link :  https://github.com/anmisha25/bdpexam2/wiki )

# Introduction

### Spark Dataframes : Created RDD and datafrrames on given data set ( world cup data set ) and executed five queries on created RDD's.

### Spark Graphframes : Graphframe is a Apache spark package which provides Graphs. Performed pagerank by creating dataframes using spark graphframes on the data set.

## (2) To Perform 5 queries on spark RDD's and dataframes

### Steps :  

* Imported all the libraries and dependencies required from spark.

* Created a Spark Context

* RDD is created and displayed with print statement

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/rdd-1.PNG)

### OUTPUT

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/o-1.PNG)

* Created a schema as below and created a dataframe out of the schema created

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/rdd-2.PNG)

## Queries

### Query -1 : To display the countries with highest number of goals

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/rdd-3.PNG)

### OUTPUT

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/o-2.PNG)

### Query -2 : To display the list of years when the host country wins the game

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/rdd-4.PNG)


### OUTPUT

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/o-3.PNG)

### Query -3 : Displaying winners in the years which end with "8" ex: 1938,1958 etc..

 ![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/rdd-5.PNG)

### OUTPUT

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/o-4.PNG)


### Query -4 : Displaying the data in the year 1958

 ![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/rdd-6.PNG)

### OUTPUT

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/o-5.PNG)

### Query -5 : Displaying the years where highest number of matches played

 ![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/rdd-7.PNG)

### OUTPUT

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/o-6.PNG)

## Comparing RDD and Dataframes

* Output is same for RDD and Dataframes.

* Schema should be given explicitly for RDD whereas in dataframes it takes implicitly from data.

* RDD runs slow and Data frames runs faster.

* RDD can be used to unstructured data whereas dataframes is limited to structured and semi-structured data.

## (4) Spark GraphX

### Steps : 

* Imported all the libraries and dependencies from spark like sqlcontext, graphframes and dataframes.

* Created a sparkcontext to connect with spark and created sqlcontext for executing sql queries.

* Created a dataframe with register template as wordgame.

* Removed all the duplicates and then created a new dataframe and created a new register template.

* Created Vertices and edges for graphframes.

* Imported graphframes and then created graph from vertices and edges.

* Pagerank algorithm is implemented on graph 

* Viewed vertices and edges after implementing pagerank.

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/graphframes-code.PNG)

### OUTPUTS

### Wordgame

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/o-11.PNG)

### Vertices

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/o-12.PNG)

### Edges

![](https://github.com/sowmyareddy14/BDP-EXAM-2/blob/master/Documentation/o-13.PNG)

## Importance of GraphX

* GraphX is an Spark API used for graph processing.

* It also extends spark RDD for generating multi-directed graph which has vertices and edges.

* It has several algorithms like triangle count, Page rank for graph processing.

* GraphX can be used on multi-directional graphs for implementing algorithms.

* GraphX preserves spark features like fault tolerance and in-memory computations.

**Limitations :** API is not supported in most languages.

## (5) 

### Idea of the project

To implement spark RDD and execute five queries on RDD's. To implement pagerank algorithm on graphframes.

### Usage of Project 

Pagerank is used for graph processing. RDD queries can get the desired data you want to view from the given data set.

### Par of Project I worked 

I worked on queries on spark RDD and implementing Pagerank algorithm.

### Challenges Faced 

No major challenges faced in the project as similar work is done in ICP's.

### Integration

No problems faced in integrating the project as we worked individually on our parts.

















