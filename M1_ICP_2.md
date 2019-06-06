_This is the In class Programming for IcP_2 from Module_1._
# Team 5
## Name:Sudheer Nimmagadda
## class ID: 21

This ICP is about the basic mapreduce program for counting the frequency of words, also the count of even/odd numbers and the count of characters in the given input.

Steps to follow:
1. You can use your own IDE. Here I used Eclipse Luna which is already there in Cloudera hadoop distribution.
2. Open Eclipse--> Click on New---> Java Project---> Name the project---> click finish.
3. Right click on the project folder--->click on package-->name the package (ex-com.code.odd).
4. Again right click on the project folder---> click on class--> Write your code in the class file for Mapper, Reducer, Runner or you can write them in different class files under same package.
5. After completing the code, you need to right click on the project folder and add external libraries as shown below.

![External Libraries](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/eclipse_external_libs.JPG)

6.You can find these libraries in /usr/lib/hadoop and /usr/lib/hadoop-0.20-mapreduce ,below are the screenshots.
![Finding External libraries](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/finding_external_libs_1.JPG)

![Finding external libraries](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/finding_external_libs_2.JPG)

7. And Finally right click on the Project folder and click on Export--> filter for jar file--> save it in your preferred directory--> click finish.

![Export to Jar](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/exporting_to_jar.JPG)

--> For the Usecase question given in lesson plan,
1. Uploading input text file to hdfs.

![input file](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/usecase/uploading_input_textfile.JPG)

2. Executing the mapreduce program using the command below in the screenshot.

![execution command](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/usecase/mapreduce_execution_command.JPG)

3. Output directory viewing using Hue.

![output directory](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/usecase/output_directory.JPG)

4. The output for usecase is in the screenshot below,

![output](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/usecase/mapreduce_output.JPG)

--> For the ICP question given in the lesson plan,
1. Upload input text file using the command below in the screenshot.

![input file](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/ICP/upload_input_file.JPG)

2. Mapreduce program execution command as in below screenshot.

![command_to_execute_mapreduce_program](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/ICP/mapreduce_execution_command.JPG)

3. Output directory viewing using Hue.

![output_directory](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/ICP/output_directory.JPG)

4. Mapreduce output for the even odd numbers.

![output_mapreduce](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/ICP/mapreduce_output.JPG)

--> For the ICP bonus question given in the lesson plan,

1. Upload input text file using the command below in the screenshot.

![input_file](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/ICP_bonus/upload_input_file.JPG)

2. Mapreduce program execution command as in below screenshot.

![Job_execution](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/ICP_bonus/mapreduce_execution_command.JPG)

3. Output directory viewing using Hue.

![output_directory](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/ICP_bonus/output_directory.JPG)

4. Mapreduce output for frequency of characters.

![mapreduce_output_bonus](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/ICP_bonus/mapreduce_output.JPG)

---> This is my HDFS directory with all the input and output directories.

![HDFS_directory](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP2/Documentation/HDFS_directory.JPG)