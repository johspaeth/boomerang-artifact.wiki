# [](#pointerbenchevaluator)PointerBenchEvaluator

This project parses the programs from PointerBench and creates, executes and evaluates all tests within PointerBench automatically. For that, the method `evaluator.Main.main()` method can be executed. Please ensure to supply the Java VM with enough memory, the program also expects the System argument BenchmarkDir to point to the `bin` folder of the PointerBench suite.

In the run configuration of main method supply as the VM arguments:

`-Xmx4g -DBenchmarkDir=/absolute/path/to/pointerbench/bin`

The program iterates over all tests of PointerBench and parses the information and invokes Boomerang, SB and DA and compares the computed result with the expected result described in the test (see functions `Benchmark.test(String,String)` and `Benchmark.alloc(int)` of [PointerBench](pointerbench.html)).

As an output the program generates the file `PointerBench-Evaluation.csv`. This will contain all information presented in the table for RQ1 of the paper. (For space reasons, we grouped the test cases in the paper.)

The `csv` file uses the following notation to represent the result of each test case:

| False Positive | False Negative | True Positive |
| :-: | :-: | :-: |
| + | x | ✓ |

In addition to that, the precision and recall values across all programs and all pointer analyses are computed. These are presented in the last rows of the `csv`.