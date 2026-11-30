# IndustryOR statement and answer comparison

This edition corrects the statements and reference answers for problems **001** and **002** in OptiMind's cleaned IndustryOR dataset. The row numbers start at 1 after the CSV header. [OptiMind snapshot](../optimind_cleaned_classified_industryor.csv) · [Corrected dataset](../industryor_corrected.csv)

| Published version | 001 reference | 002 question and reference |
| --- | ---: | --- |
| [Original IndustryOR snapshot](https://github.com/microsoft/OptiGuide/blob/main/optimind/data/comparisons/industryOR_original_vs_ours.html) | 219,816 yuan | Allocate annual production to maximize contribution over an unspecified horizon. **125** |
| [SIRL cleanup](https://github.com/Cardinal-Operations/SIRL/blob/main/test_data/IndustryOR_fixedV2.json) | 219,816 yuan | Count trained pilots available by the end of year 2. **125** |
| [CardinalOperations revision](https://huggingface.co/datasets/CardinalOperations/IndustryOR/blob/main/IndustryOR.json) | 219,888 yuan | Same wording as SIRL. **125** |
| [OptiMind cleanup](../optimind_cleaned_classified_industryor.csv) | 219,816 yuan | Optimize a ten-year allocation. **1,350** |

## 001 · Food production and worker training

The four published statements agree after normalizing whitespace. The question sets penalties for late delivery and leaves early production and storage open. Allowing free carryover is a reasonable reading of the published wording. The corrected statement specifies unlimited free carryover and zero initial and final inventory and backlog.

| Carryover rule | Gurobi optimum |
| --- | ---: |
| Free carryover | **219,600 yuan** |
| Zero inventory at the end of each week | **219,888 yuan** |

The free-carryover model has an optimal schedule that fills all orders on time by carrying 3,480 kg of food II from week 1 to week 2 and 240 kg from week 4 to week 6. Requiring each week to end with zero inventory gives the value listed in the CardinalOperations revision. The **219,816 yuan** reference differs from both results with the other model assumptions held fixed. [GurobiPy model](../problem_001.py)

## 002 · Equipment allocation and training

The original question leaves the horizon and objective unspecified. The two-year SIRL and CardinalOperations question leaves the training allocations and which graduates count by the cutoff unspecified. Its reference of **125** requires assumptions about those choices.

OptiMind's ten-year rewrite defines $x_t$ as immediate assignments from that year's deliveries and describes $\sum_t x_t$ as fleet-years. A unit assigned on delivery and active for two years counts once in the formula and twice in fleet-years.

| Reading | Objective | Gurobi optimum |
| --- | --- | ---: |
| Written formula | Count new units assigned to operations upon delivery | **225** |
| Fleet-years wording | Count each active unit once per year | **1,325** |

Both solves use the same training and operator availability rules. The formula can count at most 250 new deliveries, and the empty starting operator pool rules out immediate assignments in year 1. The model attains the resulting bound of **225**. The fleet-years reference of **1,350** would require every delivered unit to be active in years 2 through 10. This leaves 125 operators from first-year training, short of the 150 required by year 6. [GurobiPy model](../problem_002.py)

The corrected statement makes the formula's objective explicit. Replacing “operational combat jet-years” with “immediate assignments” aligns those two parts of the OptiMind prompt. A benchmark preserving the source wording can specify alongside it that the formula governs.
