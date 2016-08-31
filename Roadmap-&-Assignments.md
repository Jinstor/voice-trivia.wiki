Assignments are listed here, as well as the roadmap for said tasks.

# Roadmap

A rough visualization of the tasks to be done:

![cupcake](http://imgur.com/M1Gp6Ug.png)

# Assignments

## 1. CSV Reader (Part I)

### Summary

I need a class for easily reading lines in a CSV file, CSV standing for "**C**omma-**S**eparated **V**alues". This is simply a text file with multiple lines where columns are delimited by commas, regardless of their visual alignment. It's kind of like a ghetto Excel file. See example CSV file [here](http://www.ibm.com/support/knowledgecenter/en/SVU13_7.2.1/com.ibm.ismsaas.doc/reference/LocationsImportSample.csv?view=kc).

This class will extend an existing class used for reading through a stream of data. In our context, the stream of data would be a plain text file in CSV format.

### Specifications

All I need is a class that inherits from BufferedReader with the following criteria:

* It must be named CSVReader.
* It must inherit from BufferedReader.
* It must provide two public constructors that are identical to BufferedReader's.
* There must be a public method called readCSVLine() that returns a String array. This method will essentially call the base class' readLine() method and return the comma-separated values from that line as an array. However, be mindful that commas within quotation marks are not delimiters; i.e. the following line consists of only THREE values:
`waffles,500,"The best waffles, like, ever"`
The three values would be **waffles**, **500** and **"The best waffles, like, ever"**. Essentially, the method will call `this.readLine()`, which will return a String consisting of a single line from a CSV file that must be split and returned by the method.
* Quotation marks are to be included when parsing if they are present.
* \r and \n characters at the end of each line are to be ignored.
* If readLine() returns null when it's called, then readCSVLine() is to return null.

## 2. Trivia Sources Manager

### Summary

This static class will provide means of managing local trivia sources, whether it's loading or saving them.

### Specifications

* This will be a static class called SourceManager. All of its public members are static and this class cannot be inherited.
* A variable should define the full path of the local trivia sources folder. It must be changeable from outside the class.

### Usage

1. There should be a variable containing the full path of 

