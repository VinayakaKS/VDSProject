# BDD Package in C++

![CI](https://github.com/VinayakaKS/VDSProject/actions/workflows/cmake-single-platform.yml/badge.svg)

A Reduced Ordered Binary Decision Diagram (ROBDD) package written in C++17, with
symbolic reachability analysis on top. Built by a team of three for the
*Verification of Digital Systems* course at RPTU Kaiserslautern-Landau (winter semester 2024/25).

## What it does

- **BDD manager**: unique table (Boost-hashed) and computed table, the `ite` algorithm,
  positive/negative cofactors, and the Boolean operators AND, OR, XOR, NOT, NAND, NOR and XNOR.
- **Queries**: `topVar`, `findNodes`, `findVars`, `getTopVarName`, `uniqueTableSize`.
- **Visualisation**: `visualizeBDD` writes a BDD as a Graphviz DOT file.
- **Reachability**: given state variables, transition functions and an initial state, checks whether a
  state is reachable (`isReachable`) and how many steps it takes (`stateDistance`).
- **Benchmarks**: builds BDDs for the ISCAS-85 circuits (`benchmarks/iscas85`).

## Build and test

Needs CMake ≥ 3.10, a C++17 compiler and Boost. GoogleTest is downloaded automatically at configure time.

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/src/test/VDSProject_test                                   # unit tests (GoogleTest)
./build/src/bench/VDSProject_bench benchmarks/iscas85/<circuit>.bench   # build BDDs for a benchmark circuit
```

To view a BDD from `visualizeBDD`: `dot -Tpng bdd.dot -o bdd.png`

## Continuous integration

GitHub Actions (`.github/workflows/cmake-single-platform.yml`) builds Boost, configures and builds the
project with CMake, and runs the GoogleTest suite on every push and pull request to `master`.

## Project layout

```
src/Manager.*         BDD manager (unique table, ite, operators, visualisation)
src/Reachability.*    symbolic reachability (isReachable, stateDistance)
src/test/             GoogleTest unit tests
src/bench/            ISCAS-85 benchmark parser and circuit-to-BDD conversion
src/verify/           result verification tool from the course
benchmarks/iscas85/   benchmark circuits
```

## Team

Built by Vinayaka Kirani Srinatha, Nacer Boudad and Shangeeth. The project skeleton and
interfaces come from [RPTU-EIS/VDSProject](https://github.com/RPTU-EIS/VDSProject).

**Vinayaka Kirani Srinatha:** ite algorithm, cofactors and AND/OR/XOR; BDD visualisation
and findVars; Boost-hashed unique table; CMake testbench setup and CI Boost build;
stateDistance (reachability).
