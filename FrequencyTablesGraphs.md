# Frequency Tables and Graphics




Once we have our data in our statistical software, we need to become familiar with it.
With very small data sets you may be able to gain some understanding of the data by simply looking at the data file, but for most practical settings the data are too complicated to understand in this way.
For example, let's say you have a small section of a class that took an exam, and the exam is a math test with scores that can range from 1 to 25.
look at the following data set that contains exam scores for 10 students with their selected race categories.



-----------------------
race            score  
--------------- -------
Caucasian       6      

African Amer.   11     

African Amer.   18     

Caucasian       13     

Caucasian       15     

Other           14     

Caucasian       10     

African Amer.   9      

African Amer.   16     

Caucasian       20     
-----------------------

Table: A simple data set

Even with this very small data set, it is difficult to understand the racial composition of the class and how the exams scores are distributed across the possible values.
Much of what we do with data analysis is to take something complex and simplify it to the point we can understand it. 
The trade off is that any way we simplify data, loses information. 
We want to make sure the insight we gain out-weighs the loss of information.

Two important methods of simplifying sample data are tabling and graphing variables.
When we wish to look at out data one variable at a time, frequency tables and either bar graphs or histograms are often a good place to start.
First, we will talk about categorical variables and then numeric variables.

## Categorical Variables

For categorical variables we can create a frequency table that displays the frequency of each category represented in our data set. 
For the race variable in our simple exam score data the frequency table looks like this:



----------------------
Var1            Freq  
--------------- ------
Caucasian       5     

African Amer.   4     

Other           1     
----------------------

This table is much more informative.
We can see that half of the class is Caucasian, four students are African American,and one has selected the other racial category.
We can also use the bar plot to visualize the information in this frequency table:

![](FrequencyTablesGraphs_files/figure-html/unnamed-chunk-3-1.png)<!-- -->

Note that the bar plot simply plots the frequency of each category in our data set.
Also note the spaces between the bars. 
This spacing distinguishes the bar plot from the histogram we will discuss below.

## Numeric Variables

With numeric variables, using a simple frequency table as above is often not useful.
For example, we could just table the frequencies of each unique exam score in our data.


--------------
score   Freq  
------- ------
6       1     

9       1     

10      1     

11      1     

13      1     

14      1     

15      1     

16      1     

18      1     

20      1     
--------------

Table: Frequency table of exam scores

This is not helpful because each student has a unique exam score, so this is not really different from looking at the raw data. 
But we can create intervals for the exam scores, and look at the frequency of scores falling within those intervals. 
A good rule of thumb is to create intervals that result in 5 - 20 grouping of the variable.
I prefer to use the range of possible values when creating these intervals.
Because our exam ranges from 1 - 25, if we create intervals with a width of 5, we will get 5 possible intervals.
The following table shows how each exam score relates to these intervals.


--------------------------
score   Freq   intervals  
------- ------ -----------
6       1      (5,10]     

9       1      (5,10]     

10      1      (5,10]     

11      1      (10,15]    

13      1      (10,15]    

14      1      (10,15]    

15      1      (10,15]    

16      1      (15,20]    

18      1      (15,20]    

20      1      (15,20]    
--------------------------

We can use these intervals to create a more meaningful frequency table by tabling the frequency of scores that fall within each interval.


----------------
Var1      Freq  
--------- ------
(0,5]     0     

(5,10]    3     

(10,15]   4     

(15,20]   3     

(20,25]   0     
----------------

Now we see clearly that all of our students scored between 5 and 20 points on the exam.
We can plot these data with a histogram.

![](FrequencyTablesGraphs_files/figure-html/unnamed-chunk-7-1.png)<!-- -->

Note that the bars in a histogram are touching, which implies that the data are numeric and continuous in nature.

## Relative Frequencies and Percentage

Let's now assume that the entire school has take the same exam, and we want to compare the distribution of scores in our class to the distibution of score across the entire school.



### Frequency Tables

----------------------
Race            Freq  
--------------- ------
Caucasian       5     

African Amer.   4     

Other           1     
----------------------

Table: Class Race Frequency Table (n = 10)


----------------------
Race            Freq  
--------------- ------
Caucasian       1231  

African Amer.   570   

Other           199   
----------------------

Table: School Race Frequency Table (n = 2,000)

### Relative Frequency Tables

----------------
Race      Freq  
--------- ------
(0,5]     0     

(5,10]    0.3   

(10,15]   0.4   

(15,20]   0.3   

(20,25]   0     
----------------

Table: Class Race Relative Frequency Table (n = 10)


----------------
Race      Freq  
--------- ------
(0,5]     0.03  

(5,10]    0.2   

(10,15]   0.4   

(15,20]   0.3   

(20,25]   0.1   
----------------

Table: School Race Relative Frequency Table (n = 2,000

similarly, we can compare the relative frequencies of exam scores



----------------
score     Freq  
--------- ------
(0,5]     0     

(5,10]    0.3   

(10,15]   0.4   

(15,20]   0.3   

(20,25]   0     
----------------

Table: Class score Relative Frequency Table (n = 10)


----------------
score     Freq  
--------- ------
(0,5]     0.03  

(5,10]    0.2   

(10,15]   0.4   

(15,20]   0.3   

(20,25]   0.1   
----------------

Table: School score Relative Frequency Table (n = 2,000)


## Cumulative Frequencies

We can calculate cumulative frequencies if we want to know how many or what proportion of cases fall below or above a certain value. 
For example, if we want to know how many students in our class scored a 15 or below we can calculate the cumulative relative frequencies, which just sum all the relative frequencies including and below a particular interval.


--------------------------
score     Freq   cumfreq  
--------- ------ ---------
(0,5]     0      0        

(5,10]    0.3    0.3      

(10,15]   0.4    0.7      

(15,20]   0.3    1        

(20,25]   0      1        
--------------------------

This table shows that .70 or 70% of the students in our class scored a 15 or below.
If we want to know how many students score above a particular interval we can either calculate a cumulative frequency starting at the bottom of the table and summing up the table, or we can simply subtract the cumulative frequecy below that interval from 1.00. 
So, because .7 of the students scored 15 and below, .3, or 1 - .7, scored above 15.

