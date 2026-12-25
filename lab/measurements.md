[SYMBIOSIS](../README.md)　/　04　/　[Polski](measurements.pl.md)

# Measurement notebook

**Question 01 · Does grouping experiences improve prediction?**

At year 796, World 1 records 27,589,977 generalization trials. Each trial compares two predictions for the same action. One uses a learned category. The reference uses past outcomes for that action without separating them into categories. We score both against what actually happened. Lower error is better.

| Census interval | Trials in interval | Category error | Reference error | Relative error reduction |
|---|---:|---:|---:|---:|
| 0 → 300 | 5,403,197 | 2.105 | 3.022 | 30.4% |
| 300 → 366 | 1,757,385 | 2.290 | 3.337 | 31.4% |
| 366 → 417 | 1,440,381 | 2.546 | 3.801 | 33.0% |
| 417 → 500 | 2,311,317 | 2.604 | 3.883 | 32.9% |
| 500 → 600 | 3,902,859 | 2.720 | 4.007 | 32.1% |
| 600 → 700 | 5,519,769 | 2.787 | 4.078 | 31.7% |
| 700 → 796 | 7,255,069 | 2.840 | 4.131 | 31.3% |

Across the full run, mean error was **2.598** with categories and **3.797** for the reference, a **31.6%** reduction relative to the reference. Yet both errors rose from the first interval to the last. A persistent advantage for categories can coexist with larger mistakes.

## Check the result

1. Choose two rows in the [World 1 censuses](data/world1.csv). Subtract the earlier reading from the later one for each cumulative total.
2. Divide each change in summed error by the change in trial count. The error on one trial is the sum of absolute deviations in predicted energy and water.
3. Divide category error by reference error, subtract that ratio from one and multiply by 100. The [interval table](data/intervals.csv) rounds only the final results.

Each trial has equal weight. One resident can contribute many trials. The result cannot tell us what fraction of residents benefited. Conditions, ages and the mix of actions may all have changed.

## Reading the records

- [World 0](data/world0.csv) covers nine censuses. Residents, groups and standing structures are counts at census time. Copies, builds, losses and returns are cumulative events. Someone outside the family can pass a design to a later generation.
- [World 1](data/world1.csv) covers thirteen censuses. Active categories are summed across individual memories. Generation is the highest index among living residents. Trials, signals, births, deaths and error sums accumulate from the start. All thirteen populations reconcile with 256 founders plus births minus deaths.
- The records come from two separate SYMBIOSIS simulation archives. Lines connect selected observations and do not reconstruct intervening years. Each world has its own clock. Each series describes a single run without independent replications or validation against human populations.

---

← [World 1 · What can a resident see?](world-1.md)　·　[SYMBIOSIS](../README.md)　·　[Next experiment](next.md) →
