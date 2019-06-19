This is the wiki description for ICP_5.

# Name: Sudheer Nimmagadda
## Team ID: 5
## Class ID: 21

### Part-1:
1. First you need to start the mysql service.

![mysql_service](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part1/mysql_running.JPG)

2. List the databases for your convenience and create a database for your own and use that database.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part1/database_created.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part1/database_default_changed.JPG)

3. Next, create table and insert some records as shown below.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part1/create_table_insert_records.JPG)

4. Import the table to hadoop using sqoop as shown below.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part1/sqoop_import_command.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part1/hadoop_cat_commands.JPG)

5. Importing to a target directory using sqoop as shown below.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part1/importing_to_target_directory.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part1/importing_to_target_directory_output.JPG)

6. Verifying the import directory.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part1/output_for_target_directory_cat_command.JPG)

7. Table employee created in mysql for exporting from hadoop to sql.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part1/mysql_table_creation_for_export.JPG)

![sqoop_export_command](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part1/sqoop_export_command.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part1/sqoop_export_output.JPG)

8. After export in mysql table employee.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part1/mysql_inserted_records_after_export.JPG)

### Part-2:

1. Download the hql script and modify it according to your convenience. You can see the .hql file in my sourcecode. Then execute the hql script as shown below.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part2/hive_schema_execution_command.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part2/hive_schema_output_success.JPG)

2. Check the hive warehouse using the command shown below.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part2/hive_warehouse_for_checking_records.JPG)

3. Create a new table employee in mysql.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part2/create_table_employees_mysql.JPG)

4. Exporting table to mysql employee through sqoop.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part2/sqoop_export_command.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part2/sqoop_export_output.JPG)

5. After export mysql table looks like this.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part2/after_export_mysql_table.JPG)

### Part-3:

1. Took the stocks data and created a table and loaded data into the table.

 ![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part3/create_table_stocks_and_load_records.JPG)

2. Also create a table stocks in mysql and export the hive table to mysql using sqoop.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part3/sqoop_export_command_to_mysql.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part3/sqoop_export_to_mysql_final_output.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part3/create_table_stocks_records_from_hive_to_mysql.JPG)

3. To compute statistics.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part3/stocks_table_statistics.JPG)

4. To compute wordcount.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part3/wordcount_stocks_table_query.JPG)


![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part3/wordcount_stocks_output_1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part3/wordcount_stocks_output_2.JPG)

5. For identifying patterns.

a) To identify the stocks where difference b/w open and close prices is less than $2.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part3/stocks_open_close_difference_query.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part3/stocks_open_close_difference_output.JPG)

b) Top 10 volumes for ibm stocks.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part3/Top_10_volumes_for_IBM.JPG)

c) To identify stock with the maximum volume(val5) and show it's adjusted closing price(val6), closing price(val4).

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part3/adjusted_close_for_max_volume_ibm.JPG)

d) Using regular expression to identify a given input.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Part3/identifying_pattern_using_regular_expression.JPG)

### Bonus:

1. Saving queries results into a hive table as shown below.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Bonus_query_results_to_table/query_results_to_table.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Bonus_query_results_to_table/output_success_query_results_to_table.JPG)

---> Checking the table wordcount as shown below.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Bonus_query_results_to_table/checking_table_wordcount.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP5/Documentation/Bonus_query_results_to_table/records_in_table_wordcount.JPG)
