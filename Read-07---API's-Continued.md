# A Conversation about REST
* Roy Fielding:
   * helped write first web servers
   * sent documents across the internet
   * completed a lot of research explaining why the web works how it does
   * name is on specification for protocol that is used to get pages from servers to browsers
* How does the web work?
   * it's amazing!
   * the protocol HTTP is cable of many things
      * first part of a url tells the browser what type of protocol to use (i.e. http)
      * one of the most important breakthroughs in computing history
      * capable of describing location of something anywhere in the world from anywhere in the world
      * foundation of web
      *like GPS coordinates for knowledge & information
*Whole world wide web is built on an architectural style called "REST" which provides a definition of a "resource"
   * a web page is a "representation" of a resource
* URL's
   * tell browser that there's a concept somewhere
   * browser then ask for specific representation of concept
   * browser asks for the web page representation of the concept
* Representations is something that doesn't get used to often
   * mostly a resource has only a single representation
   * hopefully it will be used more in future because there's a bunch of new formats being created
* WEB Services or API's
   * basically it is that machines could use the web just like people do
   * computers can use the same protocols to send messages back and forth to each other
   * been happening for a long time but not strong enough to talk to all of the machines in the entire world
   * need to talk to all machines and much more
      * be able to talk to all other machines about all the stuff that's on all the other machines
      * have one machine tell another about a resource that might be on yet another machine
      * redirect example: my sister wants to borrow Great Grandma's silver water jug, I don't have it, mom has it, so I * tell my sister to get it from mom instead
   * with URL machines tell each other where things are
      * if everything that machines need to talk about has corresponding URL, then created the machine equivalent of a noun
      * the world agreeing on talking about nouns in a certain way is very important
   * machines suck because they don't have a universal noun
   * every programming language, database, or other kind of system has different way of talking about nouns
   * URL let's all of these systems tell each other about each other's nouns  