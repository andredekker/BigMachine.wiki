## Concept of horizontal and vertical partitioning 
The concept comes from the database world. Suppose data was all centralized, then you would have a single table with the rows being all patients and the columns being all the facts on these patients. But data is not centralized, but patient data is partitioned, both vertically and horizontally:

### Vertical partitioning
Patient data is said to be vertically partitioned if **different facts on the same patients are stored in different tables/domains**.
An example is that in one hospital the cardiac information is stored in the cardiology department and the cancer information in the oncology department.
To learn from vertically partitioned data patient identifiers needs to be shared between domains.

### Horizontal partitioning
Patient data is said to be horizontally partitioned if **the same facts on different patients are stored in different domains**.
An example is that in one hospital the information is stored on patients A,B,C and in another hospital information is stored on patients 1,2,3.

## Big Machine context
In the Big Machine context the problem of vertical partitioning is a priority to solve, as in many cases slivers of patient information exist in a large number of departments/domains/data sources. As a consequence, the Big Machine needs to implement secure sharing of patient identifiers. 