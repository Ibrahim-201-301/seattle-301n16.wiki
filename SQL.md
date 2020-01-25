# What is SQL?
* it is a Structured Query Language
* that allows users to query, users query, manipulate, and transform data from a relational database, 
* and provide safe & scalable storage for websites/apps

## What is a Relational Database?
* a collection of related two-dimensional tables, each with a fixed number of named columns (the attributes or properties of the table) and any number of rows of data.

## Retrieving Data
1. Write a SELECT statement (a query):
* `SELECT column1, column2 FROM table1;`
* selects column1, column2, and each row

2. Add constraints if necessary
* `SELECT column1 FROM table1 WHERE column0 = 4;`
* selects the item of column 1 that corresponds to the index column with a row of 4

3. Sort results
* `SELECT column1 FROM table1 WHERE column2 LIKE "Property Name" ORDER BY column ASC`
* selects all items in column 1 with a value in column 2 of "Property Name" and displays in ascending column order

4. Filter results
* `SELECT column1 FROM table1 WHERE column2 LIKE "Property Name" ORDER BY column ASC LIMIT 3`
* returns the same output as example 3, with a limit of 3 results

