[](#running-flowdroid-with-boomerang-sb-or-da)Running FlowDroid with Boomerang, SB or DA

Within the artifact there is a `build` folder with precompiled `jar`'s of all the projects necessary to start FlowDroid and use one of the three alias strategies. Note, as of legal reasons we cannot include the `apk` files used for the evaluation.

The folder contains two `sh` files which can be executed. The scripts will be executed for each of the Android app (`apk` file) within the `apps` folder. So, simply place some `apks` there. In addition to that, the variable `ANDROID_PLATFORM` must be set within the scripts. It must point to the directory where the [Android SDK](http://developer.android.com/sdk/index.html) are located.

`boomerang_vs_SB_vs_DA.sh` This script was used to execute the experiment in RQ2\. For the supplied applications, it runs the taint analysis FlowDroid with Boomerang, then SB, followed by DA and eventually with the original FlowDroid aliasing strategy. It produces a file `Report.csv` which contains a table with the following rows:

*   Soot Class Path - The complete soot class path (to know which app has been analyzed)
*   FlowDroid Access path length - The length of the access path used (fixed to 5 in the experiments)
*   Alias Algorithm - The chosen alias algorithm (Boomerang, DA, SB or FlowDroid)
*   Total analysis time (FlowDroid) - The complete taint analysis time
*   #Alias Queries - The triggered numbers of queries in the complete run.
*   #Alias Query Timeouts - The queries which timeout (timeout set to 1000ms)
*   #Queries (SB and DA) - The queries triggered by SB and DA (queries for a.f (e.g. with a field) can neither be handled by SB nor DA) these are not counted here.
*   Memory usage - memory usage of the complete run.
*   #Reports Flows - The number of flows from source to sink found.
*   Time spent in Alias Analysis - The time only spent within the computation of aliases.

`boomerangAVvsCC.sh`: The script used to run the experiment for RQ3\. It produces a file `AllContext_vs_FlowDroidContexts.csv`. The implementation triggers one query with AllContext (AC) and a query where only the FlowDroid contexts (FDC) are analysed. That is for FDC it follows the incomingMap of FlowDroid's forward solver. For each such two queries a row is written within the `csv` file containing:

*   Alias Result Size - The number of aliases computed
*   Alias Analysis Time - The time to answer a query
*   #Context Requests - The number of context request triggered for that query
*   #Selected Contexts - The number of context (call sites) to continue at
*   #All Possible Context - All context which could potentially be there (all call sites)