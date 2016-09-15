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

Here is the console output of the first example:

    Query: oneAlias@return in <example.Program1: void main(java.lang.String[])>

    public static void main(java.lang.String[])
    {
        java.lang.String[] args;
        java.lang.Object allocated, oneAlias, andAnother, $r0;

        nop;

        args := @parameter0: java.lang.String[];

        $r0 = new java.lang.Object;

        specialinvoke $r0.<java.lang.Object: void <init>()>();

        allocated = $r0;

        oneAlias = staticinvoke <example.Program1: java.lang.Object identity(java.lang.Object)>(allocated);

        andAnother = oneAlias;

        return;
    }

    AliasResults: {$r0 = new java.lang.Object in <example.Program1: void main(java.lang.String[])>=[oneAlias, $r0, andAnother, allocated]}

Boomerang is triggered to find all aliases and its allocation sites of variable `oneAlias` at the last statement of the method, the `return` site. The last line displays the output of the analysis, the `AliasResults`. The result is a map with keys being allocation sites and the associated value is a set of aliasing pointers to the allocation site. In the case above, the allocation site is the third statement of the method, all its aliases are listed in the value set to that allocation site and are `{oneAlias, $r0, andAnother, allocated}`.


`exampleTarget` - Three example programs which are analysed. These can be modified to further experiment with the analysis and its results.

