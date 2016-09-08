**Question:**

Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.

**Description:**

**Transformations:**

**Map:**
The Map transformation in spark, the input is given by passing elements as a function where the map transformation returns a distributed dataset.

**SortByKey:**

The SortByKey transformation in spark where key value pairs are paired based on the order of K. The key value pairs could be sorted in ascending or descending order based on the requirement.

**ReduceByKey:**
In this transformation the values for each keys are reduced and returns corresponding key          value pairs. The number of reduce function could be specified as per the requirement.

**Actions:**

**takeOrdered(n, [ordering]):** 
Returns the first n elements in a particular order as specified in the action.

**foreach(func):**
This will run a function on each element of the dataset. This action is usually done for interacting with the External Storage Systems.


**Screen Shots:**

[[https://github.com/MudduLatha/Real-Time-Big-Data-Analytics-Assignments/blob/master/Assignment2/Documentation/Assignment2.JPG]]


[[https://github.com/MudduLatha/Real-Time-Big-Data-Analytics-Assignments/blob/master/Assignment2/Documentation/Assignment2Output.JPG]]

[[https://github.com/MudduLatha/Real-Time-Big-Data-Analytics-Assignments/blob/master/Assignment2/Documentation/Assignment2MapReduce.PNG]]