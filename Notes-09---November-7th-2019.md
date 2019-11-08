# **Cache Invalidation**

## Warm-up exercise
* Example of a server "server.js":
```
'use strict';

// Application Dependence
const express = require('express');
const cors = require('cors');
const dotenv = require('dotenv');

// Application Setup
dotenv.config();
let PORT = process.env.PORT || 9999;
const app = express();
app.use( cors() );

app.get('/people', (req,res) => {
   let names = ['Sean', 'Chloe', 'Ned', 'Cindy'];
   let people = names.map( (value,idx) => {
      return {name:value};
   });
   res.status(200).json(people);
});

app.use('*', (req, res) => {
   res.status(404).send('WTH?');
});

app.use( (err,req,res) => {
   res.status(500).send('Server Error');
});

app.listen( PORT, () => console.log(`Listening on port ${PORT}`));
```

## Review code challenges

## Introduction of today's code challenge topic
* The heart of a "Refactor" is that the "Tip of the Iceberg" (what is visually seen by clients) has no change but runs more efficiently.
* Saving to a local database (once something has been looked up) instead of looking through an API is preferred because it's faster to look at the database then to go through a third party.

## Code review of lab assignment

## Data modeling and schemas (continued)

## Primary keys, foreign keys, and joins

## Code Demo
* A ".then" must return a promise

## Lab Preview