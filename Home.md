# Boomerang Artifact Evaluation

This is the artifact which was evaluated for the paper Boomerang: Demand-Driven Flow- and Context-Sensitive Pointer Analysis for Java which is published as part of the ECOOP 2016 conference. It is a bundle to be able to evaluate soundness and precision of the alias analyses Boomerang, SB[1] and DA[2]. In addition to that the artifact can be used to run it on arbitrary Android applications.

It consists of six Eclipse projects:

* [Boomerang](boomerang) - Contains examples on how to use Boomerang.
* [PointerBench](pointerbench) - The Benchmark suite to evaluate precision and soundness of general pointer analyses.
* [PointerBenchEvaluator](pointerbenchevaluator) - Parser and driver to execute and evaluate all queries of PointerBench with Boomerang, SB and DA, as used in RQ1 of the paper.
* [SBandDA](sbandda) - Contains the implementation of the analyses as referred to SB and DA in the paper. </p></li>
* [soot-infoflow-alias](soot-infoflow-alias) - Adopted FlowDroid integration for Boomerang, SB and DA.
* [soot-infoflow-android](soot-infoflow-android) - FlowDroid's implementation to be able to run on Android.

To run the experiments **RQ1** use method `evaluator.Main.main()`from the [PointerBenchEvaluator](wiki/pointerbenchevaluator.html) project. Supply `-Xmx4g -DBenchmarkDir=/absolute/path/to/pointerbench/bin` as additional VM arguments.

For the experiments conducted in **RQ2** and **RQ3**, see the detailed instruction in the [soot-infoflow-android](s) project.

[1] **Refinement-based context-sensitive points-to analysis for Java.** 

by Manu Sridharan and Rastislav Bodík

[2] **Demand-Driven Context-Sensitive Alias Analysis for Java**

by Dacong Yan, Guoqing Xu and Atanas Rountev
