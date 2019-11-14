# **Database Normalization (Explained in Simple English)**

## Introduction to Database Normalization
* process used to organize a database into tables & columns
* idea is that a table should be about a _specific_ topic & that only supporting topics included
* spreadsheet containing information about sales people & customers serves several purposes example:
   * identify sales people in your organization
   * list all customers your company calls upon to sell product
   * identify which sales people call on specific customers
* by limiting a table to one purpose you reduce the number of duplicate data contained w/in your database
* this eliminates some issues stemming from database modifications
* to achieve objectives, some rules must be established
   * as applying these rules, new tables are formed
   * progression from unruly to optimized passes through several normal forms
* thee normal forms most databases adhere to using
* as tables satisfy each successive database normalization form;
   * they become less prone to database modification anomalies
   * more focused toward a sole purpose or topic
* understand the [definition of a database table](https://www.essentialsql.com/what-is-a-database-table/)

## Reasons for Database Normalization
* three main reasons to normalize a database:
   1. to minimize duplicate data
   2. to minimize or avoid data modification issues
   3. to simplify queries
* example of data that has **NOT** been modified:

| EmployeeID | SalesPerson | SalesOffice | OfficeNumber | Customer1 | Customer2 | Customer 3 |
|------------|:-----------:|------------:|-------------:|----------:|----------:|-----------:|
| 1003       | Mary Smith  | Chicago     | 312-55-1212  | Ford      | GM        |            |
| 1004       | John Hunt   | New York    | 212-555-1212 | Dell      | HP        | Apple      |
| 1005       | Martin Hap  | Chicago     | 312-555-1212 | Boeing    |           |            |

* first thing to notice is this table serves many purposes to include:
   1. identifying the organization's sales pople
   2. Listing sales offices & phone numbers
   3. associating a salesperson w/ a sales office
   4. Showing each salesperson's customers
* as a DBA this raises a red flag
* general practice is to see tables that have one purpose
* having table serve many purposes introduces many of the challenges;
   * namely
   * data duplication
   * data update issues
   * increased effort to query data

## Data Duplication & Modification Anomalies
* notice that for each SalesPerson we have listed both the SalesOffice & OfficeNumber
* there is duplicate sales person data
* duplicated information presents two problems:
   1. it increases storage & decrease performance
   2. it becomes more difficult to maintain data changes
* consider if we move Chicago office to Evanston, IL
   * to properly reflect this in our table, we need toupdate the entries for all the SalesPersons currently in Chicago
   * example is a small sample but if it were more extensive, it could involve hundreds of updates
* these situations are modification anomalies
   * database normalization fixes them
   * there are three modification anomalies that can occur:

### Insert Anomaly

| EmployeeID | SalesPerson | SalesOffice | OfficeNumber     | Customer1 | Customer2 | Customer3 |
|------------|:-----------:|------------:|-----------------:|----------:|----------:|----------:|
| 1003       | Mary Smith  | Chicago     | 312-555-1212     | Ford      | GM        |           |
| 1004       | John Hunt   | New York    | 212-555-1212     | Dell      | HP        | Apple     |
| 1005       | Martin Hap  | Chicago     | 312-555-1212     | Boeing    |           |           |
| **???**    | **???**     | **Atlanta** | **312-555-1212** |           |           |           |

* there are facts we cannot record until we know information for the entire row
* in example we cannot record a new sales office until we also know the sales person
* why is that?
   * because we need to provide a primary key to create the record
* in our case this is the EmployeeID

### Update Anomaly

| EmployeeID | SalesPerson | SalesOffice | OfficeNumber     | Customer1 | Customer2 | Customer3 |
|------------|:-----------:|------------:|-----------------:|----------:|----------:|----------:|
| 1003       | Mary Smith  | Chicago     | **312-555-1212** | Ford      | GM        |           |
| 1004       | John Hunt   | New York    | 212-555-1212     | Dell      | HP        | Apple     |
| 1005       | Martin Hap  | Chicago     | **312-555-1212** | Boeing    |           |           |

* in this case we have the same information in several rows
* there are multiple updates that need to be made if the office number changes
* inconsistencies appear if we don't update all rows

### Deletion Anomaly

| EmployeeID | SalesPerson | SalesOffice | OfficeNumber     | Customer1 | Customer2 | Customer3 |
|------------|:-----------:|------------:|-----------------:|----------:|----------:|----------:|
| 1003       | Mary Smith  | Chicago     | 312-555-1212 | Ford      | GM        |           |
| _1004_     | _John Hunt_ | _**New York**_ | _**212-555-1212**_ | _**Dell**_ | _**HP**_ | _**Apple**_ |
| 1005       | Martin Hap  | Chicago     | 312-555-1212 | Boeing    |           |           |

* Deletion of a row causes removal of more than one set of facts
* example; if John Hunt retires:
   * then deleting that row causes us to lose information about New York office