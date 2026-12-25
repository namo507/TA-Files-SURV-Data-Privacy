# Teaching survey data privacy with R

If a protected dataset preserves average earnings, will it also preserve the relationship between earnings in successive years? I used that question in my work as a teaching assistant to help students evaluate what an analyst can still learn after a disclosure control method changes the data.

The materials pair assignment briefs with point allocations, R solutions and the data used in each exercise. Start with the student brief, work through the calculations independently and use the annotated solutions to check the reasoning.

## An example from the first assignment

The [LaLonde exercise](First_homework_assignment_2025.pdf) includes three versions of the same 445 records. Calculating the correlation between 1974 and 1975 earnings gives a direct way to see what the two noise mechanisms preserve.

| Version | Object in the R workspace | Earnings correlation |
| --- | --- | ---: |
| Original | `lalonde` | 0.655 |
| Independent noise | `ll.noise1` | 0.533 |
| Correlated noise | `ll.noise2` | 0.647 |

The correlated noise preserves this particular relationship more closely. The next question is whether the same holds for a treatment coefficient and its standard error. Neither comparison alone establishes whether a release protects individual respondents.

```mermaid
flowchart TD
    A["Choose a statistic in the original survey"] --> B["Compare noise mechanisms"]
    A --> C["Analyze synthetic replicates"]
    B --> D["Inspect correlations and regression estimates"]
    C --> E["Combine estimates and account for uncertainty"]
    D --> F["Assess analytical utility"]
    E --> F
    F --> G["Check logical consistency and disclosure risk"]
```

## Three assignments

| Exercise | Main task | Teaching materials |
| --- | --- | --- |
| [Noise addition](First_homework_assignment_2025.pdf) | Compare plausible values, correlations and treatment estimates across protected versions. | [Point guide](First_homework_assignment_w_points.docx) · [Exercise 1 solution](Solution_HW1_Exercise1.R) |
| [Inference after synthesis](Second_homework_assignment_2025.pdf) | Analyze five partially synthetic Current Population Survey replicates and combine estimates for a mean, a proportion and a regression coefficient. | [Point guide](Second_homework_assignment_w_points.docx) · [R solution](Solution_HW2.R) |
| [Generating synthetic data](Third_homework_assignment_2025.pdf) | Compare tree-based and parametric synthesis, enforce consistency between coverage variables and examine attribute disclosure risk. | [Point guide](Third_homework_assignment_w_points.docx) · [R solution](solution_HW3.R) |

## Reproduce the first comparison

From a fresh R session in the repository root, run the following.

```r
load("lalonde.RData")
versions <- list(original = lalonde, independent = ll.noise1, correlated = ll.noise2)
round(vapply(versions, function(d) cor(d$re74, d$re75), numeric(1)), 3)
```

For the second assignment, load `synthetic_cps.RData` before running the calculations beginning at Exercise 1. The third script loads `nhis.RData` and `cps5000.RData` and uses `synthpop` and `knitr`. Its closing table contains example results written into the script. Use the computed objects above it to interpret a fresh run.
