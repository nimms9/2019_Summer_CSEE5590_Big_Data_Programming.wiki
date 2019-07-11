This is the wiki page for Module-2 ICP-4.

# Name: Sudheer Nimmagadda

## Class ID: 21

### Team ID: 5

**Q1.** Spark Streaming using log file generator.

Below is the code screenshot for generating log files and doing the word count on each log file.

Log file generator code:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/1/Log_file_Gen_code.JPG)

Word Count On each log file code:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/1/word_count_from_each_logFile_code.JPG)

Output:

First execute streaming.py and after some time execute file.py.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/1/output_1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/1/output_2.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/1/output_3.JPG)

**Q2.** Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.

Below is the code screenshot for streaming words through a port number 5000 and the word count appears in the terminal of pycharm.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/2/code_word_count.JPG)

Output:

First start the port through netcat in command prompt and then execute wordcount.py.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/2/output_1.JPG)

Below is the code screenshot for file streaming through tcp socket and doing the word count:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/2/code_word_count_automatic_from_socket_listen.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/2/socket_listen_code_file_stream.JPG)

Output:

First execute socketlisten.py and then after execute fullwordcount.py .

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/2/output_socket_listen.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/2/output_word_count_automatic_from_socket.JPG)

**Q3.** Spark Streaming for Character Frequency using TCP Socket.

Below is the code for streaming character frequency using spark streaming:

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/3/char_freq_code.JPG)

Output:

First start the netcat in command prompt with port number 5000 and then execute charfreq.py .

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/3/output_1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M2_ICP4/Documentation/3/output_2.JPG)


