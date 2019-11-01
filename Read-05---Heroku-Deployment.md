* error pages shouldn't happen and they are annoying
* steps in this version of a deployment:
   1. use Node.js as a server part technology for task
   2. use Heroku cloud application platform to turn local server into world wide server
* how Node.js will be used
   * it is an open source, cross=platform runtime environment
   * allows to build server-side and networking apps
   * written in JavaScript and can be run within the Node.js runtime on any platform
   * must be installed in order to use
* server code example:
`var http = require("http");
http.createServer(function(request, response) {
   response.writeHead(200, {"Content-Type": "text/plain"});
   response.write("It's alive!");
   response.end();
}).listen(3000);`
* to check in browser: http://localhost:3000/
* to verify it's a web server and not just a piece of code:
   1. can check with a smartphone
   2. hypothetically laptop's IP address within local network is "192.168.1.101"
   3. connect through the server of the 3000th port (for this example)
   4. typing http://192.168.1.101:3000/ in browser
* this is a client-server model 
 