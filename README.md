# java-micro-fuzzer

A prototype that uses a genetic algorithm to search for Java method inputs that cause unusually high run time or memory use. The target is inefficient algorithmic complexity ([CWE-407](https://cwe.mitre.org/data/definitions/407.html)), the bug class behind many algorithmic denial-of-service attacks.

## Status

This is a research prototype and does not find vulnerabilities yet.

| Part | State | Where |
|:--|:--|:--|
| Input generation, random and edge cases | Written | `InputGenerator` |
| Crossover and mutation for strings, numbers, arrays, collections and maps | Written | `GeneticOperators` |
| Evolution loop: elitism, tournament selection, stagnation limit, diversity injection | Written | `GeneticInputEvolver`, `Population` |
| Fitness functions | Written, but not yet selectable from a request | `FitnessFunction` |
| Java agent that instruments methods with ASM | Written | `FuzzerAgent`, `PerformanceTransformer`, `SecurityTransformer` |
| Execution harness | Stub: builds a test case but does not call the target method | `FuzzerController` |
| Vulnerability detection and regression analysis | Stub: uses placeholder rules and data | `VulnerabilityDetector` |
| Dashboard | Layout only | `DashboardView` |

## How it works

This is the intended loop. Step 2 is still a stub, so it does not run end to end yet.

1. Build a starting population from random inputs and edge cases.
2. Run the target method with each input and record time and memory.
3. Score each input by how much it amplifies time and memory against a baseline.
4. Keep the best inputs, then breed the rest with tournament selection, crossover and mutation.
5. Inject new inputs if the population becomes too similar. Stop after a set number of generations without improvement.

## Building

The project is designed as a multi-module Maven build on Java 17, but the files were uploaded into one folder. **It does not build from a fresh clone** until the module folders are restored. Each source file's `package` line shows where it belongs.

Default settings for the genetic algorithm, limits and profiling are in `application.yml`.

## Next steps

- [ ] Restore the module folders and remove the compiled `.class` files
- [ ] Write an execution harness that runs targets with time and memory limits
- [ ] Feed real measurements into the regression analysis
- [ ] Confirm the approach on a known slow case, such as a backtracking regular expression

## Responsible use

Run this only against code you own or have permission to test.

## License

MIT. A `LICENSE` file still needs to be added.
