# Analysis of Algorithms: Java modules

This repository is a Maven multi-module Java 17 project with one module per problem. Open the root `pom.xml` as a Maven project in your IDE; `cloud-task-assignment` (Problem 1) and `test-suite-minimization` (Problem 2) import as their own modules.

```text
AoA-project/
  pom.xml                         # parent / reactor build
  cloud-task-assignment/          # Problem 1: maximum flow
    pom.xml
    src/main/java/
      CloudTaskBenchmark.java
    BENCHMARK.md
    results/                      # original benchmark measurements
    analysis/                     # Python analysis and plots
    target/                       # generated classes and executable JAR
  test-suite-minimization/        # Problem 2: NP-completeness
    pom.xml
    src/main/java/testmin/        # source code (packages listed below)
    src/test/java/testmin/        # JUnit 5 tests
    results/                      # benchmark CSVs
    figures/                      # plots generated from the CSVs
    scripts/plot.py
  report/
    main.tex                      # single LaTeX source, including Java listing
    main.pdf
    figures/
```

## Build and verify

Requirements: Java 17 and Maven 3. Run from the repository root:

```sh
mvn package
java -jar cloud-task-assignment/target/cloud-task-assignment-1.0-SNAPSHOT.jar --self-test
```

`mvn package` builds both modules. It also runs the 26 JUnit tests of `test-suite-minimization`; `cloud-task-assignment` has no JUnit/Surefire test classes. To build one module only, use `mvn -pl cloud-task-assignment package` or `mvn -pl test-suite-minimization package`.

The explicit self-test command runs the worked example and 672 tiny cases against an exhaustive optimizer.

For an IDE run configuration, choose `CloudTaskBenchmark` as the main class, `cloud-task-assignment` as the classpath module, and the module directory as the working directory. Set program arguments to `--self-test` for verification.

## Problem 1: Cloud Task Assignment

### Benchmark and report

Run benchmarks from the module directory so relative output paths match the analysis:

```sh
cd cloud-task-assignment
java -Xms512m -Xmx512m -jar target/cloud-task-assignment-1.0-SNAPSHOT.jar --out=results/local
python3 analysis/analyze.py --input=results/default --output=analysis
```

Use a new benchmark output directory to preserve the recorded `results/default` measurements. See the module's `BENCHMARK.md` for all parameters. The PDF and single-file LaTeX source are in the repository-root `report/` directory, outside the Java module, and their relative figure paths still work.

## Problem 2: Regression Test-Suite Minimization

Given tests that each cover a set of requirements, choose the fewest tests that
still cover every requirement. The decision version is NP-complete (reduction
from Vertex Cover); this module implements a greedy heuristic, an exact
baseline, the reduction, and benchmarks.

### Layout

| Package | Contents |
|---|---|
| `testmin.model` | `TestCase`, `Instance`, `Solution` (immutable, validated) |
| `testmin.algo` | `Minimizer` interface, `GreedyMinimizer`, `ExactMinimizer` (branch and bound) |
| `testmin.verify` | `CoverageVerifier`: polynomial-time certificate check (NP membership) |
| `testmin.reduction` | `Graph`, `VertexCoverReduction` (VC ≤p test-suite minimization) |
| `testmin.gen` | `InstanceGenerator`: seeded, always-feasible random instances |
| `testmin.bench` | `RuntimeBenchmark`, `QualityBenchmark` → CSV in `results/` |
| `scripts/plot.py` | Figures from the CSVs |

### Benchmarks and plots

After `mvn package`, run from the module directory:

```sh
cd test-suite-minimization
java -cp target/classes testmin.bench.RuntimeBenchmark results
java -cp target/classes testmin.bench.QualityBenchmark results
python3 scripts/plot.py
```

The plotting script needs matplotlib, numpy and scipy. It reads `results/`
and writes `figures/`.

### Complexity

* Greedy: O(k·m + N + n). Here m is the number of tests, n the number of requirements,
  N the total coverage size and k the number of tests selected.
  Approximation ratio ≤ H(d) ≤ ln d + 1, where d is the largest test size.
* Verifier: O(m + n + N).
* Reduction: O(|V| + |E|).
* Exact: exponential worst case; small instances only.

### Results summary (from the included run)

* Runtime: fitted model `time ≈ 0.18 ns·(k·m) + 3.2 ns·(N + n)` (two constants
  fitted to the same 18 points). R² = 0.991 on absolute time, 0.93 on a log
  scale (sparse 0.69, dense 0.98). The sparse family's ratio of measured time to
  the model is 0.99–1.07 from m = 4000 up, but higher on small inputs, where fixed
  overheads dominate. The dense family's ratio stays at about 0.65–0.75 up to
  m = 6000, then rises to 1.06, possibly due to cache effects (not measured). The
  measurements are consistent with O(k·m + N + n) at larger sizes.
* Quality: on 630 small instances, greedy was optimal 61% of the time. The mean
  ratio to the optimum was 1.05 and the worst was 1.43, far below the theoretical
  H(d) bound (≥ 2.28).

## Module structure

These are Maven build modules. A Java Platform Module System descriptor (`module-info.java`) is not required for this project layout. The current Java source and measured benchmark inputs have been preserved byte-for-byte during the move.
