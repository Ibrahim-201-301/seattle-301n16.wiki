# What is SQL?
* it is a Structured Query Language
* that allows users to query, users query, manipulate, and transform data from a relational database, 
* and provide safe & scalable storage for websites/apps

## What is a Relational Database?
* a collection of related two-dimensional tables, each with a fixed number of named columns (the attributes or properties of the table) and any number of rows of data.

## Retrieving Data
1. Write a SELECT statement (a query)
`SELECT column1, column2, ...
FROM table1;`
selects column1, column2, and each row
<br>
`SELECT * 
FROM table1;`
selects all columns of data

2. Add constraints if necessary
`SELECT column1
FROM table1
WHERE column0 = 4;`
selects the item of column 1 that corresponds to the index column with a row of 4

3. Filter and sort results
`code`

