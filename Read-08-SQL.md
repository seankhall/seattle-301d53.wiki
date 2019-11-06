# **SQL**

## What is SQL?
* SQL = Structured Query Language
* language designed to allow both technical & non-technical users query, manipulate, & transform data froma relational database
* due to simplicity, SQL database provide safe & scalable storage for millions of websites & mobile applications
* Many popular SQL databases:
   * SQLite
   * MySQL
   * Postgres
   * Oracle
   * Microsoft SQL Server
   * all of them support common SQL language standard
   * but each implementation can differ in the additional features & storage types it supports

## Relational Databades
* Before learning SQL syntax, it's important to have a model for what a relational database actually is
* Relational database represents a collection of related (two-dimensional) tables
* Each of the tables are similar to an Excel spreadsheet
   * w/ a fixed number of named columns
   * any number of rows of data
* Example - Department of Motor Vehicles had a database:
   * find a table containing all the known vehicles that people in state are driving
   * table might need to store individual data of each vehicle:
      * model name
      * type
      * number of wheels
      * number of doors
* In that example database, could find additional related tables containing information:
   * list of all registered drivers in state
   * types of driving licenses that can be granted
   * driving violations for each driver
* By learning SQL, goal is to learn how to answer specific questions about this data
   * "What types of vehicles are on the road have less than four wheels?"
   * "How many models of cars does Tesla produce?"
   * Which will help us make better decisions down the road