### The goal of the project
I could formulate the goal as "to have traditional static-typed language on the Web". But more realistically it is: to built my own compiler (never did it before but always wanted).

### How to use
You can use the project as any other JavaScript library. There is no third-party dependencies. The project is developing using nodejs so you may have some additional operations to accommodate nodejs source modules in your project. All source code is under src/ folder. Compiler entry point is oc.js.

### Usage examples
There is no hosted page to see how the compiler work for now. Help wanted! ;)
But you can build a test html page locally and see how it works. Run build.cmd (Python 2.x or 3.x is required). It will make _out/os.js (glued nodejs modules) and _out/oberonjs.html. Open oberonjs.html in the browser and try the compiler!

### State of development
* Only one mudule can be compiled. No IMPORT's (IMPORT JS is supported to bind to JavaScript host (browser) environment).
* No SYSTEM module.
* Not all built-in functions are implemeneted.
* No inner procedures.
* Bugs to fix in complex expressions (related to operator precedence).
* Bugs to fix in visibility scopes.
* All included tests are passing.