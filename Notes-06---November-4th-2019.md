# _**Node.js, Expressions, & NPM**_
## Feedback Review
## Warm-Up
   * [Warm-Up](https://codepen.io/briannations/pen/MWWQVwd)
## Code Review: Deployment
   * Steps in how to deploy an app
## WRRC Overview (Web Request Response Cycle)
   * req -> request
   * res -> response
   * R. E. S. T. -> representational state transfer
      * used to communicate over http
   * ![WRRC Example Image](https://codefellows.slack.com/files/U0BLDGJN7/FPXF8AC0Z/wrrc.png)

## Intro to Node & Express
   * how do I write asynchronous code? -> instead, ask how do I make an asynchronous request?
## Demo
   * use npm (node package manager) for projects 
   * cdn = content delvivery network
   * make server first
   * package json file is crucial, it will communicate with npm
   * name & version should always be in a package json
   * npm install --save express = npm i express
   * be able to create a server from scratch through muscle memory by the end of 301!
   *dump this whole package/thing -> "require('express')"
   *dotenv = hold port
   *cors = making request to server
   *process.env.PORT || 3000 = if there isn't any available ports, run on 3000 (kind of like a fallback in case you forget to specify)
   *const app = express(); = gives route methods
   *curl = ?
   *install "Postman" before class tomorrow which is a GUI
   *"mkdir data && cd data" = make a fold and go into that fold you just made

### Demo Code
```'use strict';

// npm packages - 3rd party
require('dotenv').conFig()
const express = require('express');
const cors = require('cors');

// application constant
const app = express();
const PORT = process.env.PORT || 3000;

app.get('/cool', (request, response) => {
response.send('cool data from the /cool route');
});

app.get('/location', (request, response) => {
// send the users current location back to them
const geoData = require('./data/geo.json');
const city = request.query.data;
const locationData = new Location(city, geoDat);
response.send(locationData);
});

function Location(city, geoData) {
this.search_query = city:
this.formatted_query = geoData.results[0].formatted_address;
this.latitude = geoData.results[0].geometry.location.lat;
this.longitude = geoData.results[0].geometry.location.lng;

app.listen(PORT, () => {
console.log('listening on PORT ${PORT}');
});
```

## Assignment prep