# API's

## Warm Up
* java has functions
* "void main" returns nothing
* "main" just runs, it goes
* every language has "for" loops
* "add" in java is the same as "push" for javascript
* GET (<-)
* POST (+)
* DELETE (-)
* PUT (~)
* Example of "Resting Code":
```
int votesSoFar = tally.get(key);
tally.put(key, votesSoFar + 1);
```

## Code Review
* EPOCH Time = M.S. < 1/1/70 GMT
* What is Express?
* What are Headers?
* "port = 3000"?
* Deploy System: DEV -> BRANCH -> DEV.HEROKU.COM
* Want to normalize data and make it small
* Express only reads code from top to bottom

## Introduction of today's code challenge topic
* What does "ASYCH" mean? -> long data will be ran last
* promise templet:
```
do some work .....
idk when you finish
but when you do
   then give me the data
   -or-
   error
```
* "Call Stack" uses V8 and node and javascript use the same engine
   * lunch tray = LIFO last first, last off
```
let foo = "bar";
let age = 100;

function birthday(age) {
   // fetch will be ran later and at the end because it is an example of long running code
   fetchTheCalendar();
   doSomeMath();
   buySomeCandles();
   wrapTheStuff();
   // declare function
   return age + 1;
}

birthday();

console.log(foo);
```
* Promise example:
```
let longTask = (status) => {
   return new Promise( (resolve, reject) => {
      let timer = Math.floor( Math.random() * 10000);
      setTimeout( () => {
         if( status ) { resolve(`Good (${status}) / ${timer}`); }
         else { reject('Bad'); }
      }, timer)
   })
}

// $.get(url).then() ....

longTask('First One')
   .then( result => console.log('Task', result) );
   .catch( error => console.log.error(error) );

longTask('xxxxxx')
   .then( (result) => {
      console.log('Task', result);
      return result;
   })
   .then( (moreResults) => {
      console.log('I also see ...', moreResults);
   })
   .catch( error => console.log.error(error) );

longTask('i - 1').then( result => console.log(result).catch( error => console.log.error(error) );
longTask('i - 2').then( result => console.log(result).catch( error => console.log.error(error) );
longTask('i - 3').then( result => console.log(result).catch( error => console.log.error(error) );
longTask('i - 4').then( result => console.log(result).catch( error => console.log.error(error) );
longTask('i - 5').then( result => console.log(result).catch( error => console.log.error(error) );
longTask('i - 6').then( result => console.log(result).catch( error => console.log.error(error) );
```

## Code review of lab assignment
* "npm i express dotenv cors" = the three that are always needed
* "npm i -g nodemon" or "npm i -L nodemon" for windows
* "npm install superagent" acts like a browser
* "decodeURIComponent('')"

## Functional Programming Concepts / Code Demo
```
'use strict';

require('dotenv').config();

// App dependicies
const express = require('express');
const cors = require('cors');

// Initializers
const PORT = process.env.PORT || 3000;
const app = express();
app.use(cors());

// New trick
app.get('/location', locationHandler);
app.get('/weather', weatherHandler);
app.use(*), notFoundHandler);
app.use(errorHandler);

function locationHandler(request, response) {
   // Get some real data from a real api
   // let rawData = require('./data/geo.json');
   // let location = new Location('seattle', rawData);
   // response.status(200).json(location);

   const url = 'https://maps.googleapis
   .com
   .env

   console.log(url);

   superagent.get( url )
      .then( rawData => {
         let location = new Location(request.query.data, rawData.body);
         response.status(200)
      })
   .catch
}

function Location(city, locationData) {
      this.search_query: '',
      this.formatted_query: rawData.results[0].formatted_address,
      this.latitude: rawData.results[0].geometry.location.lat,
      this.longitude: rawData.results[0].geometry.location.lng,
}

function weatherHandler(request, response) {
   // Replace with actual data
   const url = ``;

   superagent.get(url)
      .then( weatherData => {
         const weatherSummaries = [];
         weatherData.body.daily.data.forEach( (day) => {
            weatherSummaries.push( new Weather

   const weatherData = require('./data/darksky.json');
   const weatherSummaries = {};

   weatherData.daily.data.forEach( (day) => {
      weatherSummaries.push( new Weather(day) )
   });

   response.status(200).json(weatherSummaries);
}

function Weather(day) {
   this.forecast = day.summary;
   this.time = new Data( day.time * 1000).toString().slice(0,15);
}

function notFoundHandler(request, response) {
  response.status(404).send('Not Found');
}

function errorHandler(error, request, response) {
  response.status(500).send(error);
}

app.listen( PORT, () => console.log(`App up on ${PORT}`));
```

## Lab Preview