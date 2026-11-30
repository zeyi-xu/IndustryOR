# IndustryOR GurobiPy benchmark

## Sources

- **Original IndustryOR (ORLM, 2024).** ORLM introduced 100 benchmark problems from eight industries. [ORLM paper](https://arxiv.org/html/2405.17743)
- **CardinalOperations revision.** The maintainers updated the original 100-problem dataset on Hugging Face. [Revised dataset](https://huggingface.co/datasets/CardinalOperations/IndustryOR) · [Dataset revision](https://huggingface.co/datasets/CardinalOperations/IndustryOR/commit/b00811923f167cdf4ae1677c33cd61d4eea78f48)
- **SIRL cleaned edition (2025).** SIRL released a separate cleanup of IndustryOR. [SIRL release notes](https://github.com/Cardinal-Operations/SIRL#news) · [Benchmark files](https://github.com/Cardinal-Operations/SIRL/tree/main/test_data)
- **OptiMind cleaned edition (2025).** Microsoft's classified 99-problem CSV is the direct source for this release. [OptiMind paper](https://arxiv.org/abs/2509.22979v1) · [Source CSV](https://github.com/microsoft/OptiGuide/blob/main/optimind/data/optimind_cleaned_classified_industryor.csv)

The original IndustryOR data are under CC BY-NC 4.0. The OptiMind MIT license notice is reproduced below. [IndustryOR dataset card](https://huggingface.co/datasets/CardinalOperations/IndustryOR) · [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) · [OptiMind notice](https://github.com/microsoft/OptiGuide/blob/main/optimind/LICENSE)

## Scope of this release

This release covers all **99 OptiMind cases**, including production planning, lot sizing, transportation, and assignment. Each row contains a problem classification, a statement, a numerical reference answer, and a `model_file` entry. The 99 independently implemented GurobiPy models are in `code/`. [Corrected CSV](industryor_corrected.csv) · [Example model](code/problem_001.py)

The corrected CSV has SHA-256 `90d61ca7dc93e4dcb946da692fb3a77d959b870e1e624116659d7893bdc7591b`.

## CSV changes and discrepancies

We changed the `question` and `answer` fields in **rows 001 and 002**. The given demands, rates, and quantities carry over, and the revised statements specify the rules used by the models. The other 97 rows retain OptiMind's classification, statement, and reference answer.

| CSV row | Statement and model | OptiMind answer | Our CSV answer | Gurobi optimum |
| --- | --- | ---: | ---: | ---: |
| 001 | The revised statement allows free inventory carryover and requires zero ending stock and backlog. The model enforces weekly stock balances and minimizes wages plus delay penalties. | 219,816 yuan | 219,600 yuan | 219,600 yuan |
| 002 | The revised statement counts new machines assigned to operations upon delivery. The model maximizes that count subject to annual operator availability and fleet balances. | 1,350 | 225 | 225 |
| 030 | The statement and answer come from OptiMind. The model uses the stated hourly processing rates. | 1,190.38 yuan | 1,190.38 yuan | 1,190.41 yuan |

### Published versions and objective checks

- **001.** Original IndustryOR, SIRL, the CardinalOperations revision, and OptiMind use the same wording apart from formatting. The revised **219,888 yuan** matches a solve with zero carryover, an additional constraint. The corrected CSV makes free carryover and the week-8 ending conditions explicit.
- **002.** SIRL and the CardinalOperations revision share a two-year question with reference **125**. For OptiMind's ten-year question, the written formula gives **225** and the fleet-years wording gives **1,325** under the same timing and capacity rules. Both differ from OptiMind's **1,350**.

## How statements match models

Each row's `model_file` field gives the filename of its Python script in `code/`. For example, the first row maps to `code/problem_001.py`. Each model encodes the row's input data, decision variables, constraints, and objective. For verification, we compared the computed objective with the CSV answer and counted a match when `abs(computed - answer) / (1 + abs(answer)) < 1e-6`.

All 99 models reached optimality. They match **96 of 99** OptiMind answers and **98 of 99** answers in our CSV. Row 030 is the remaining discrepancy. [Modeling assumptions](https://github.com/zeyi-xu/IndustryOR/blob/efd2a789c8a254b2af3f4b2fcfab36e69f1b84cb/README.md#modeling-assumptions)

## Run a model

From the repository root, install GurobiPy and run the model for row 001.

```sh
python -m pip install gurobipy==14.0.0
python code/problem_001.py
```

## OptiMind license notice

```text
MIT License

Copyright (c) 2025 Microsoft

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:
The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
