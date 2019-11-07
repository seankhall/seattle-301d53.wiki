# **SQL**

## Warm-Up

```
// Incorrect
const express = require(express);

app.get('username', req, res => {
  const userInfo = {};

  userInfo.name: request.username,
  userInfo.password: request.password

  response.sendFile('index.html', 'style.css')
})

app.listen(() => "Listening on Port 3000");

// Correct
'use strict';

const express = require('express');

app.get('/username', (req, res) => {
  const userInfo = {};

  userInfo.name = req.username;
  userInfo.password = req.password;

  res.sendFile('index.html', 'style.css')
})

app.listen(() => "Listening on Port 3000");
```
* Use tutorials on building back-end code

## Intro to SQL/Relation Data
* CRUD create read update delete
* DBMS database management system
* SQL structured query language
* SQL is very declarative
* DDL data definition language
* schma
* "primary key" = set this ___
* "varchar(##)" = can only use the amount of characters that are defined
* example of SQL to update something in correct in javascript
```
pg
client.query(
UPDATE articles
SET author = Kevin Bacon
WHERE author = Keven Bacron
)
```
* "createdb" creates a database
* "touch schema.sql" makes a schema file in sql

## Intro to PostgressSQL

## Let's Build
* "psql -d demodb -f schema.sql"
* "psql -l"
* "npm init -y" installs and answers yes to everything
* "npm i express dotenv pg" installs files that are needed
* demo example for jqry
* property = value apersan 
```
DROP TABLE IF EXISTS people;
CREATE TABLE people (
   id SERIAL PRIMARY KEY,
   first_name VARCHAR(255),
   last_name VARCHAR(255)
);
```
* demo example of jqry
```
'use strict';
// 3rd party dependencies
require('dotenv').config();
const express = require('express');
const pg - require('pg');

// application constants
const app = express();
const PORT = process.env.PORT;

// DB setup
const client = new pg.Client(process.env.DATABASE_URL);
client.on('err', err => {throw err;});

app.get('/', (req, res) => {
   res.status(200).json({ name: 'sean'})
});

// localhost:3000/add?first=sean&last=hall
app.get('/add', (req, res) => {
   let firstName = req.query.first;
   let lastName = req.query.last;
   let SQL = 'INSERT INTO people (first_name, last_name) VALUES ($1, $2) RETURNING *';
   let safeValues = [firstName, lastName];
   client.query(SQL, safeValues)
});

client.connect()
   .then(() => {
      app.listen(PORT, () => {
         console.log(`listening on ${PORT}`);
      })
   })
   .catch(err => {
      throw `PG startup error ${err.message}`
```
* example of a .env file:
```
PORT = 3000
DATABASE_URL=postgress://YourUserName:YourPassword@YourHost:5432/YourDatabase
```