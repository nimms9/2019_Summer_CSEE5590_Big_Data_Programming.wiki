This is the wiki page for Module-2 Lab-2.

# 1. Name: Sudheer Nimmagadda (class ID: 21)
# 2. Name: Jaya Prakash Ravella (class ID: 25)

## Team ID: 5

### Objective:

This Lab assignment gives hands on experience using spark in scala as well as pyspark where you will get to know from basic spark programming to spark graph algorithms.

### Tools Used:
1. Intellij Idea
2. Pycharm IDE
3. Windows cmd

### Questions-Solutions:

**Q1.** Hadoop Map Reduce Algorithm to find facebook mutual friends.

Below is the Basic block diagram for map reduce,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/1/mapreduce_diagram.JPG)

The code is written in pyspark and the screenshots are attached below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/1/code_1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/1/Code_2.JPG)

Dataset screenshot is attached below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/1/dataset.JPG)

The above dataset given for us is hard to program and understand. so we create our own data as given in the first lab assignment.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/1/own_data.JPG)

The mapper output and reducer output for the given dataset are attached below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/1/mapper_output_dataset.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/1/reducer_output_dataset.JPG)

The mapper and reducer output for own data are attached below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/1/own_data_mapper_op.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/1/own_data_reducer_op.JPG)

**Q2.**  Spark Data Frames on FIFA world cup dataset

a) As specified in the question we first created a structfield type and then we used that schema on dataframe. The screenshots are attached below.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/schema_code_1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/schema_code_2.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/schema_for_dataframe.JPG)

The output for the above schema look like below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/schema_1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/schema_2_3.JPG)

b) Perform 10 intuitive questions in Dataset.

Query-1: Most Number of goals scored by teams in finals.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q1_code.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q1_output.JPG)

Query-2: Calculating the average no:of goals scored in worldcups by teams.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q2_code.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q2_output.JPG)

Query-3: Calculating the most no:of times countries hosted in world cups.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q3_code.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q3_output.JPG)

Query-4: Most no:of matches won by players in world cups.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q4_code.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q4_output.JPG)

Query-5: Most no:of worldcups won by players.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q5_code.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q5_output.JPG)

Query-6: Goals scored greater than 3 by home teams.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q6_code.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q6_output.JPG)

Query-7: Most no:of goals scored by teams in world cups.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q7_code.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q7_output.JPG)

Query-8: Most no:of world cups where players are part of.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q8_code.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q8_output.JPG)

Query-9: Pattern recognition for the country.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q9_code.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q9_output.JPG)

Query-10: World cups won by distinct countries.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q10_code.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_a_b/q10_output.JPG)

c) Perform any 5 queries in Spark RDD’s and Spark Data Frames. Compare the results.\

Query-1:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/q1_code.JPG)

Output:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/q1_o1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/q1_o2.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/q1_o3.JPG)

Query-2:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/q2_code.JPG)

Output:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/q2_o.JPG)

Query-3:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/q3_code.JPG)

Output:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/q3_o.JPG)

Query-4:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/q4_code.JPG)

Output:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/q4_o.JPG)

Query-5:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/q5_code.JPG)

Output:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/q5_o.JPG)

Schema used are given below for the above 5 queries.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/schema_1_2.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/schema_3.JPG)

Comparison:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/2/Part_c/comparison.JPG)

RDDs(Apache spark) offers low level functionality and control where as dataframes offer higher functionality.

**Q3.** Perform Word Count on Twitter Streaming Data using Spark.

First of all you need to create twitter developer access account and fill in the required information as shown below.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/3/Development.JPG)

After then create an app and name the app of your own as shown below.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/3/app_created.JPG)

After then at the 'Keys and tokens ' you can see the keys available to access the data.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/3/keys.JPG)

Then below code is written in pyspark where you will write a socket binding program as well as the developer keys in python and then other program written to compute word count.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/3/code_1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/3/code_2.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/3/code_3.JPG)

Output:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/3/output_1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/3/output_2.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/3/output_3.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/3/output_4.JPG)

**Q4.** Spark Graphx Task on Nashville meetup dataset.

a)

Below code written in pyspark where member-edges and member-meta data is taken from kaggle repository.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/4/using_pyspark_member_data/code.JPG)

Output:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/4/using_pyspark_member_data/output_1.JPG)

The page rank and the source to destination weight for the given member id's are shown below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/4/using_pyspark_member_data/output_2.JPG)

We have taken group-edges and meta-groups from kaggle repository where the code is written in scala. Below are the screenshots,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/4/using_scala_group_data/code_1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/4/using_scala_group_data/Code_2.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/4/using_scala_group_data/code_3.JPG)

Schema for the vertices and edges are shown below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/4/using_scala_group_data/schema_1_2.JPG)

Output:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/4/using_scala_group_data/output_1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/4/using_scala_group_data/output_2.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/4/using_scala_group_data/output_3.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_Lab2/Documentation/4/using_scala_group_data/output_4.JPG)

b) State importance of using graphx on the chosen dataset.

For member-data in pyspark,

In real time page rank is used to rank web sites. It is a way of evaluating the importance of website pages. For the data set we used, we first made a vertex for each member. So in network graph each member is a node. Then we create the edge b/w two vertices and allot a weight as a relationship. With this result ready, the page rank is determined to which destination and source, it is the most popular and significant (path,node) in the network graph.

For group-data in scala,

Graphx are mainly used for distributed processing of graphs. For example, where a graph is very large with huge no:of vertices and edges then it is difficult to process on a single state machine. Then we need to use parallel computation. Here, we used group-id to produce vertices and group-1,group-2 taken from the dataset which is used to produce edges for the graphs. In the final step a graph is produced as shown above in the code screenshots.

### References:

1. [https://docs.databricks.com/spark/latest/graph-analysis/graphframes/graph-analysis-tutorial.html#graph-processing-primer](https://docs.databricks.com/spark/latest/graph-analysis/graphframes/graph-analysis-tutorial.html#graph-processing-primer)

2. [https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html#basic-graph-and-dataframe-queries](https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html#basic-graph-and-dataframe-queries)

3. [https://data-flair.training/blogs/apache-spark-rdd-vs-dataframe-vs-dataset/](https://data-flair.training/blogs/apache-spark-rdd-vs-dataframe-vs-dataset/)

4. [https://stackoverflow.com/questions/52563151/pyspark-finding-friend-recommendations-for-users-based-on-mutual-friends](https://stackoverflow.com/questions/52563151/pyspark-finding-friend-recommendations-for-users-based-on-mutual-friends)

5. [https://www.toptal.com/apache/apache-spark-streaming-twitter](https://www.toptal.com/apache/apache-spark-streaming-twitter)

### Contributions:

Sudheer Nimmagadda-

Wiki documentation, code upload and screenshots, mapper code for facebook mutual friends and its corresponding mapper output for both datasets, creating a struct schema and processing it to a dataframe for FIFA worldcup data and first 5 queries on the FIFA world cup data, first 3 queries on FIFA worldcup data for spark RDD's vs data frames, twitter word count program and the developer access keys, pyspark program graph on member data from nashville and also its importance, half video dubbing (52%)

Prakash Ravella-
 
Reducer code for facebook mutual friends and its corresponding reducer output for both datasets, next 5 intuitive queries on the FIFA world cup data, next 2 queries on FIFA worldcup data for spark RDD's vs data frames, socket listening program for twitter word count, scala program graph on group data from nashville and also its importance, half video dubbing (48%)
