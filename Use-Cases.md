# Top-down Use Cases

Computer-based tree algorithms and data structures have many uses, such as these:

* parsing
* code generation (compilers)
* event scopes (DOM bubble-up / bubble-down, file events)
* variable scopes / namespaces
* code execution (sql query execution, stacks)
* debugging
* type hierarchies
* html modifications and queries (jQuery)
* dealing with database indexes (b+ trees)
* various graphics applications
* complex data transformations and data storage
* file systems
* memory organization
* histories (git)
* configuration management
* dependency management (npm, bower, apt-get)
* implementations of various algorithms (heapsort)
* security levels / isolation
* other information problems

Some of these categories include graphs other than just trees, especially acyclic directed graphs.
Categories may also overlap. There are many ways to organize them.
Non-computing trees can be found, including various human organizations such as militaries and corporations, not to mention the plants themselves.

# Use Cases by Algorithm

Tree Building
* parsing
* code generation

Tree traversal / search
* html queries
* source code history searches
* collision detection
* dependency loading
* html styling
* adding events to HTML DOM
* creating indexes

Subtree Replacement
* html restructuring
* code optimization
* code generation

Removing Cycles
* Printing data
* Routing

Some of these categorizations are my own guesses.

# Use Cases by Data Structure

Radix Trees
* substring search
Heaps
* sorting
Binary Trees
* indexes
B+ Trees
* indexes

# Important Implementations of Tree Algorithms

* HTML DOM (WebKit / Blink (Chrome), Gecko (Firefox), EdgeHTML (IE), JSDom)
* jQuery
* XML
* JSON / Javascript
* Compiler scopes and type hierarchies (GCC, LLVM, JDK, V8, many many more...)
* Code execution (JVM)
* File Systems (ext4, ntfs)
* Database indexes (Oracle, Postgres, Microsoft SQL Server, MySQL)
* Dependency Managers (npm, bower, apt-get, yum, Maven)
* Code change management (git, mercurial, Perforce, svn)
* DNS