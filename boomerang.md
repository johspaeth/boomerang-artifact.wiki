#Boomerang

Boomerang is a demand-driven context and flow-sensitive points-to and all alias analysis for Java. 
A user can query for an arbitrary variable at a statement within a program and can expect 
(1) its allocation sites across the program, that is the statements at which the object may have been created
and (2) a set of variables (local variables or parameters to the method) which point to that same allocation site.

The project contains two different source folders (and uses Boomerang as a binary):

`example` - Four simple usage scenarios, setting up Soot with a program under analysis and some queries are executed. Simply run the method `main` method of the `example.Example` class.
A first simple query triggers a query on a local variable (with empty field graph). Therefore, one has to supply the name of the local variable (as String), the method within which the query is executed and the number of the statement at which the query will be triggered.
The second examples shows how a query with an access graph can be triggered.
The third and fourth example show how the client-driven context-resolution produces different results.

`exampleTarget` - Three example program which are analysed. These can be modified to further experiment with the analysis and it's results.

      