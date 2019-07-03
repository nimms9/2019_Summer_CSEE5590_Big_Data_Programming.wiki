This is the wiki page for ICP-1 in module-2.

# Name: Sudheer Nimmagadda
## class ID: 21
### Team ID: 5

### Prerequisites:
1. Intellij Idea 2019.1.1
2. Install scala tools while installing Intellij Idea 2019.1
3. a) Create a project in scala and select SBT after that run a sample program

   b) Set the hadoop home directory to (Drive_Letter)://winutils in the program

### ICP Description and screenshots:

### Q1. Spark program on word count with two transformations and two actions.

----> Program:

![code](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/1/code_project_structure.JPG)

Here we used transformations map,flatmap,reducebykey and in actions we used count, foreach, take.

-----> Input File:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/1/input_file.JPG)

----> Build SBT file:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/1/build_sbt.JPG)

-----> exit code 0 output:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/1/terminal_exit_code_0.JPG)

-----> output file:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/1/output.JPG)

### Q2. Secondary Sorting:

-----> Code:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/2/code_project_structure.JPG)

Here we split the input by "," and used the map, after then we used groupbykey, mapvalues in the reducer phase.

----> Input file:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/2/input_file.JPG)

-----> Build SBT file:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/2/build_sbt.JPG)

-----> pairs RDD output:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/2/pairs_RDD_output.JPG)

-----> List RDD output:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/2/list_RDD_output.JPG)

-----> Terminal exit code output:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/2/terminal_exit_code_0.JPG)

-----> Output files:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/2/val_x_output.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/2/val_y_output.JPG)

### Bonus:

----> Code and Output:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/Bonus/code_project_structure_output.JPG)

Here we used collection and hash maps for the frequency count of characters.

----> Build SBT file:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP1/Documentation/Bonus/build_sbt.JPG)

