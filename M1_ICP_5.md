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

