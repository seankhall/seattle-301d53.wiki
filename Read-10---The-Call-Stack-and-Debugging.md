# **Call Stack**

* A mechanism for an interpreter to keep track of its place in a script that calls multiple functions
   * like the JavaScript interpreter in a web browser
   * what function is currently being run & what functions are called from within that function, etc
* When a script calls a function:
   * interpreter adds it to the call stack
   * then starts carrying out the function
* Any functions that are called by that function are:
   * added to the call stack further up
   * run where their calls are reached
* When the current function is finished:
   * the interpreter takes it off the stack & resumes execution where it left off in the last code listing
* If the stack takes up more space than it had assigned to it:
   * it results in a "stack overflow" error