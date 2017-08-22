# GettingDataIntoSPSS_R
William Murrah  
August 21, 2017  



The first step in analyzing data is often getting the data into your chosen software.
In this tutorial, I demonstrate how to manually enter data into SPSS and R as well as how to import existing date from two common formats.

## Manually Entering Data 

Let's assume you had the following data on five students grades you wanted to enter into SPSS and R. You have 5 cases, in this example students, and two variables, the student's name and their grade.

Student | Grade
--------|-----
Bob     | 95
Sarah   | 98
Mary    | 80
Frank   | 82
Pat     | 78

### SPSS

In SPSS you can enter data the same way you would for many spreadsheet programs (e. g. Excel, Googlesheets). 
But before you do that you will want to enter information about the two variables.
Click on the variable tab in the lower left corner of the SPSS Data Editor.
Then enter the information about each variable.
Name the variable, select the appropriate variable type, label the variable so it is clear what information is captured by each variable, and select the appropriate scale of measurement.

![](spss/manualVar.jpg)
![](spss/manualVar2.jpg)

With your variables defined, you are ready to enter the data.
Click the data view in the bottom left corner of SPSS and enter the data in the empty cells. 
The rows represent different cases, and the columns diffeent variables.
Enter the values as below:

![](spss/manualData.png)
You can also enter data manually using SPSS syntax.

```
data list list
/ Name Grade.
begin data 
1  95
2   98
3   80
'Frank'  82
'Pat'  78
end data.

value labels 
Name
1 'Bob'
2 'Sarah'
3 'Mary'
4 'Frank'
5 'Pat'.

variable labels
Name "Student names"
Grade "Student grade".

variable level
Name (Nominal)
grade (scale).
```

Notice that the `Name` variable was entered as unique numbers and then labelled with the names using the `VALUE LABELS` command. 
This is not the only way to do this, but makes the most sense to me.
Note I also labels the variables and set the measurement scale using syntax.
See the *SPSS Command Syntax Reference* manual accessible in the help menu for more details about these and other commands.

### R

To manually enter the data into R you want to create a dataframe.
You can do this with the following code:


```r
student_grades <- data.frame(
  name = c("Bob", "Sarah", "Mary", "Frank", "Pat"),
  grade = c(95, 98, 80, 82, 78)
)
```

This creates an object named `df` that contains the two varibles and related data.

You can view the data frame by typing the name of the object into R as you see below followed by the resulting output.


```r
student_grades
```

```
   name grade
1   Bob    95
2 Sarah    98
3  Mary    80
4 Frank    82
5   Pat    78
```


## Importing Data

### SPSS


### R

