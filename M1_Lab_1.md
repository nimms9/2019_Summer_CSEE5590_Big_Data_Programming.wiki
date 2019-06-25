This is the wiki report for Lab-1.

# Team ID:5
## Team Member-1: Sudheer Nimmagadda (Class ID: 21)
## Team Member-2: Jaya Prakash Ravella (Class ID: 25)

### Objective:

1. To learn MapReduce effectively
2. To practice hive and solr queries on big amounts of data from kaggle.

### Approaches to the given questions:

### Q1. For Finding facebook common friends. 

As the description is given clearly in the question here is the mapreduce diagram for finding facebook common freinds.

![mapreduce_diagram](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/1/mapreduce_diagram.JPG)

The source code and input/output screenshots are as follows,

1. we used eclipse IDE and the code for the mutual friends is in below screenshot,

![Eclipse_IDE](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/1/eclipse_code_libraries.JPG)

2. As we did in second icp session we need to export jar file so that we can execute commands as shown below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/1/hadoop_create_directory_for_input.JPG)

![Creating_directory_uploading_input_file](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/1/hadoop_fs_put_jar_commands.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/1/hadoop_jar_command_output.JPG)

The above screenshot are for creating a directory in hdfs for input and uploading the input file to the input directory and running the hadoop jar command to execute the mapreduce program.

3. So, after executing the mapreduce program we can view the output using HUE the screenshots as follows,

Input/Output Directories,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/1/Hue_input_output_dirs.JPG)

Input txt file view,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/1/input_hue_view.JPG)

Output txt file view,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/1/output_hue_view.JPG)

### Q2. The usecase program counting and getting the maximum for each symbols.

For this question we used multiple documents as input where each input file consists of specific symbols with specific value and also we set a combiner class and at the last reducer phase we get the maximum value for each symbol.

So, we did this one too in eclipse,

1. The eclipse IDE with code and libraries as in the screenshot below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/2/eclipse_code_libraries.JPG)

2. Hadoop commands for making a directory and uploading the input files and running the mapreduce program are shown in the screenshot below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/2/hadoop_fs_mkdir_put_jar_commands.JPG)

3. The terminal output after running the mapreduce program we get the combine input records and combine output records along with reduce input/output records as well as the shuffling records. These are shown in the screenshot below.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/2/terminal_output_combine_records.JPG)

4. The input files here are shown below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/2/input1_hue_view.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/2/input2_hue_view.JPG)

5. The output file is shown below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/2/output_hue_view.JPG)

### Q3. For the hive query question we used the zomato restarant data and we cleaned the data like removing unwanted columns and the columns like address and locality are cleaned so that csv file is correctly uploaded to the hive.

1. Here we used a complex data type for cuisines the ARRAY<STRING> as shown in the screenshot below with create and load data.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_create_table.JPG)

2. Below we performed queries using builtin functions and pattern recognition , wordcount etc.

Query-1:

Used Builtin function concat,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_query_1.JPG)

Query-2:

Used Builtin function count,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_query_2.JPG)

Query-3:

Used Pattern Matching,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_query_3.JPG)

Query-4:

Sub Query- Top n from every group(rating_text="Very Good" and rating_text="Good"),

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_query_4_1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_query_4_2.JPG)

Query-5:

Used Builtin functions for complex data types,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_query_5.JPG)

Query-6:

Condition used for the complex data type,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_query_6.JPG)

Query-7:

used Word Count

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_query_7.JPG) 

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_query_7_1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_query_7_2.JPG)

Query-8:

CASE Builtin function

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_query_8.JPG)

Query-9:

Country code="1" average rating

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_query_9.JPG)

Query-10:

Average length of the restaurant name for country code="30"

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/3/hive_query_10.JPG)

### Q4. For the solr also we used the same data i.e zomato

For this question we created a instance directory and collection. We edited the schema.xml with the fields according to the zomato data. Below are the screenshots for editing the schema file and creating instance directory,collection commands.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_instancedir.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_schema_edit.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_upload_configs_create_collection.JPG)

---> Finally, we copy the data and paste the data in the document section as shown below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_submit_document.JPG)

Running the queries on the data using the document,

Query-1:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_query_1.JPG)

Query-2:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_query_2.JPG)

Query-3:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_query_3.JPG)

Query-4:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_query_4.JPG)

Query-5:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_query_5.JPG)

### Nested Queries from here on zomato data

Query-6:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_query_6.JPG)

Query-7:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_query_7.JPG)

Query-8:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_query_8.JPG)

Query-9:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_query_9.JPG)

Query-10:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_Lab1/Documentation/4/solrctl_query_10.JPG)

The zomato data are included in the source code directory named with respective question_numbers.
 
## References:
1. [mapreduce_finding_friends](http://stevekrenzel.com/finding-friends-with-mapreduce)

2. [hive_complex_data_types](https://acadgild.com/blog/hive-complex-data-types-with-examples)

3. [hive_guide](https://acadgild.com/blog/hive-beginners-guide)

4. [nested_solr_queries](https://lucidworks.com/2009/03/31/nested-queries-in-solr/)

5. [nesting_documents_solr](https://medium.com/@pablocastelnovo/nesting-documents-in-apache-solr-12ef44ea2901)

### Contributions:

Sudheer Nimmagadda: Resolved mapper code for finding facebook friends, Reducer and combiner part for usecase counting and getting maximum value,cleaning zomato data for both solr and hive, resolved complex data types for for hive query question and 5 queries like builtin functions, pattern matching with complex data types, solr nested queries and editing the schema file, github repository and report preparation (53 %)

Prakash Ravella: Resolved reducer code and Driver code for finding facebook friends, Mapper and Driver code for usecase counting and getting maximum value, Average rating/ Top n subquery/ Word Count /Average length queries for hive question, solr queries with specific conditions and sorting and also creating instance directory and collection. (47 %)

