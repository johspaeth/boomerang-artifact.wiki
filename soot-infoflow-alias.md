[](#adjusted-alias-strategies-for-flowdroid)Adjusted Alias Strategies for FlowDroid

This project is forked from [FlowDroid](https://github.com/secure-software-engineering/soot-infoflow) and shows the integrations of Boomerang (as well as SB and DA analyses).

For information on how to run FlowDroid on Android application (as done in RQ2/RQ3) [soot-infoflow-android](sootinfoflowandroid.html).

## [](#boomerang-integration)Boomerang integration

The main part of the integration is done within class `BoomerangAliasStrategy` within the package `soot.jimple.infoflow.aliasing`. There are two different types of statements at which queries are triggered.

1.  At field write statements, for aliases of the base is being asked, to all of these the tail of the access path of FlowDroid is attached.

2.  Upon exiting a callee to a callsite, aliases to the exiting parameter can exist. Therefore a query is triggered here as well. Both will eventually call the method `queryBoomerang`. Within that, Boomerang is being called. At this part, the describe client-driven context-resolution is shown. The client just supplies a `FlowDroidContextRequester` this is how Boomerang follows the incoming map of FlowDroid's forward solver.

## [](#integration-of-sb-and-da)Integration of SB and DA

How SB and DA are used to retrieve the same information, can be found in the class `SBorDAAliasStrategy` in the same package. At field writes we iterate over all local variables and check for aliases. As for Boomerang, this must also be done upon exiting form a callee to a callsite.