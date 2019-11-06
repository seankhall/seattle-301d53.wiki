# **Refactoring JavaScript for Performance & Readability**

## Overview
* Middle ground between speed & comprehension is where _good code_ lives
* Times you might want to refactor code:
   * before submitting a Pull Request
   * at the start of a story or bug

## Scenario
* Accepting a long URL & return a short URL that forwards visitors to the long URL
* There are two functions
```
// Unrefactored code

const URLstore = [];

function makeShort(URL) {
  const rndName = Math.random().toString(36).substring(2);
  URLstore.push({[rndName]: URL});
  return rndName;
}

function getLong(shortURL) {
  for (let i = 0; i < URLstore.length; i++) {
    if (URLstore[i].hasOwnProperty(shortURL) !== false) {
      return URLstore[i][shortURL];
    }
  }
}
```
* Problem: what happens if ```getLong``` is called w/ a short URL that isn't in the store?
   * nothing is explicitly returned so ```undefined``` will be returned
   * not sure how we're going to handle that
   * be explicit & throw an error so that problems can be spotted during development
* Performance-wise
   * be careful if you're iterating through a flat array very often
   * especially if it's a core piece of your program
   * refactor here is to change the data-structure of ```URLstore```
* Currently, each URL object is stored in array
   * visualize this as a row of buckets
   * when wanting to convert short to long:
      * on average we need to check half of those buckets before we find the correct short URL
      * what if we have thousands of buckets?
      * we perform this hundreds of times a second?
* Answer is to use some form of hash function, which Maps & Sets use under the surface
   * a hash function is used to map a given key to a location in the hash table
   * below, this happens when we place our short URL into the store in ```makeShort``` & when we get it back out in ```getLong```
   * depending on how you're measuring run time:
       * result is that _on average_ we only need to check one bucket
       * no matter how many total buckets there are!
```
// Refactored code

const URLstore = new Map(); // Change this to a Map

function makeShort(URL) {
  const rndName = Math.random().toString(36).substring(2);
  // Place the short URL into the Map as the key with the long URL as the value
  URLstore.set(rndName, URL);
  return rndName;
}

function getLong(shortURL) {
  // Leave the function early to avoid an unnecessary else statement
  if (URLstore.has(shortURL) === false) {
    throw 'Not in URLstore!';
  }
  return URLstore.get(shortURL); // Get the long URL out of the Map
}
```
* For those examples, we assumed that the random function wouldn't clach
   * 'Cloning TinyURL' is a common system design question & very interesting one at that
   * what if random function does clash?
   * it's easy to tack on addendums about scaling & redundancy