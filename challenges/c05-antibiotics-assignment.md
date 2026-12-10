# Antibiotics

Lea 10-5-2026

*Purpose*: Creating effective data visualizations is an *iterative* process; very rarely will the first graph you make be the most effective. The most effective thing you can do to be successful in this iterative process is to *try multiple graphs* of the same data.

Furthermore, judging the effectiveness of a visual is completely dependent on *the question you are trying to answer*. A visual that is totally ineffective for one question may be perfect for answering a different question.

In this challenge, you will practice *iterating* on data visualization, and will anchor the *assessment* of your visuals using two different questions.

*Note*: Please complete your initial visual design **alone**. Work on both of your graphs alone, and save a version to your repo *before* coming together with your team. This way you can all bring a diversity of ideas to the table!

<!-- include-rubric -->

# Grading Rubric

<!-- -------------------------------------------------- -->

Unlike exercises, **challenges will be graded**. The following rubrics define how you will be graded, both on an individual and team basis.

## Individual

<!-- ------------------------- -->

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some task **q**’s left unattempted | All task **q**’s attempted |
| Observed | Did not document observations, or observations incorrect | Documented correct observations based on analysis |
| Supported | Some observations not clearly supported by analysis | All observations clearly supported by analysis (table, graph, etc.) |
| Assessed | Observations include claims not supported by the data, or reflect a level of certainty not warranted by the data | Observations are appropriately qualified by the quality & relevance of the data and (in)conclusiveness of the support |
| Specified | Uses the phrase “more data are necessary” without clarification | Any statement that “more data are necessary” specifies which *specific* data are needed to answer what *specific* question |
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the [style guide](https://style.tidyverse.org/) |

## Submission

<!-- ------------------------- -->

Make sure to commit both the challenge report (`report.md` file) and supporting files (`report_files/` folder) when you are done! Then submit a link to Canvas. **Your Challenge submission is not complete without all files uploaded to GitHub.**

``` r
library(tidyverse)
```

```         
## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
## ✔ dplyr     1.2.1     ✔ readr     2.2.0
## ✔ forcats   1.0.1     ✔ stringr   1.6.0
## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
## ✔ purrr     1.2.2     
## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
## ✖ dplyr::filter() masks stats::filter()
## ✖ dplyr::lag()    masks stats::lag()
## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors
```

``` r
library(ggrepel)
```

*Background*: The data$$1$$ we study in this challenge report the [*minimum inhibitory concentration*](https://en.wikipedia.org/wiki/Minimum_inhibitory_concentration) (MIC) of three drugs for different bacteria. The smaller the MIC for a given drug and bacteria pair, the more practical the drug is for treating that particular bacteria. An MIC value of *at most* 0.1 is considered necessary for treating human patients.

These data report MIC values for three antibiotics—penicillin, streptomycin, and neomycin—on 16 bacteria. Bacteria are categorized into a genus based on a number of features, including their resistance to antibiotics.

``` r
## NOTE: If you extracted all challenges to the same location,
## you shouldn't have to change this filename
filename <- "./data/antibiotics.csv"

## Load the data
df_antibiotics <- read_csv(filename)
```

```         
## Rows: 16 Columns: 5
## ── Column specification ────────────────────────────────────────────────────────
## Delimiter: ","
## chr (2): bacteria, gram
## dbl (3): penicillin, streptomycin, neomycin
## 
## ℹ Use `spec()` to retrieve the full column specification for this data.
## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.
```

``` r
df_antibiotics %>% knitr::kable()
```

| bacteria                        | penicillin | streptomycin | neomycin | gram     |
|:--------------------------------|-----------:|-------------:|---------:|:---------|
| Aerobacter aerogenes            |    870.000 |         1.00 |    1.600 | negative |
| Brucella abortus                |      1.000 |         2.00 |    0.020 | negative |
| Bacillus anthracis              |      0.001 |         0.01 |    0.007 | positive |
| Diplococcus pneumonia           |      0.005 |        11.00 |   10.000 | positive |
| Escherichia coli                |    100.000 |         0.40 |    0.100 | negative |
| Klebsiella pneumoniae           |    850.000 |         1.20 |    1.000 | negative |
| Mycobacterium tuberculosis      |    800.000 |         5.00 |    2.000 | negative |
| Proteus vulgaris                |      3.000 |         0.10 |    0.100 | negative |
| Pseudomonas aeruginosa          |    850.000 |         2.00 |    0.400 | negative |
| Salmonella (Eberthella) typhosa |      1.000 |         0.40 |    0.008 | negative |
| Salmonella schottmuelleri       |     10.000 |         0.80 |    0.090 | negative |
| Staphylococcus albus            |      0.007 |         0.10 |    0.001 | positive |
| Staphylococcus aureus           |      0.030 |         0.03 |    0.001 | positive |
| Streptococcus fecalis           |      1.000 |         1.00 |    0.100 | positive |
| Streptococcus hemolyticus       |      0.001 |        14.00 |   10.000 | positive |
| Streptococcus viridans          |      0.005 |        10.00 |   40.000 | positive |

``` r
# sorting instead of alphabetical order
# df_antibiotics <- df_antibiotics |>
#   mutate(bacteria = fct_reorder(bacteria, penicillin)) ####fix it here idk
```

# Visualization

<!-- -------------------------------------------------- -->

### **q1** Prototype 5 visuals

To start, construct **5 qualitatively different visualizations of the data** `df_antibiotics`. These **cannot** be simple variations on the same graph; for instance, if two of your visuals could be made identical by calling `coord_flip()`, then these are *not* qualitatively different.

For all five of the visuals, you must show information on *all 16 bacteria*. For the first two visuals, you must *show all variables*.

*Hint 1*: Try working quickly on this part; come up with a bunch of ideas, and don’t fixate on any one idea for too long. You will have a chance to refine later in this challenge.

*Hint 2*: The data `df_antibiotics` are in a *wide* format; it may be helpful to `pivot_longer()` the data to make certain visuals easier to construct.

#### Visual 1 (All variables)

In this visual you must show *all three* effectiveness values for *all 16 bacteria*. This means **it must be possible to identify each of the 16 bacteria by name.** You must also show whether or not each bacterium is Gram positive or negative.

``` r
df_antibiotics |>
  pivot_longer(
    cols = c(penicillin, streptomycin, neomycin),
    names_to = "antibiotic",
    values_to = "effectiveness"
  ) |>
    mutate(bacteria = fct_reorder(bacteria, effectiveness)) |>
    ggplot(
      mapping = aes(
        x = antibiotic,
        y = bacteria,
        fill = effectiveness
      )
    ) +
    geom_tile() +
    facet_wrap(~ gram) +
    scale_fill_gradient2(
      low = "cornflowerblue",
      mid = "darkseagreen1",
      high = "darkmagenta",
      midpoint = 0.1,
      transform = "log10"
    ) +
    theme(
      axis.text.x = element_text(
        angle = 45,
        vjust = 1,
        hjust = 1
      )
    )
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.1-1.png)<!-- -->

#### Visual 2 (All variables)

In this visual you must show *all three* effectiveness values for *all 16 bacteria*. This means **it must be possible to identify each of the 16 bacteria by name.** You must also show whether or not each bacterium is Gram positive or negative.

Note that your visual must be *qualitatively different* from *all* of your other visuals.

``` r
df_antibiotics |>
  pivot_longer(
    cols = c(penicillin, streptomycin, neomycin),
    names_to = "antibiotic",
    values_to = "effectiveness"
  ) |>
  ggplot(
    mapping = aes(
      x = antibiotic,
      y = effectiveness,
      color = gram
    )
  ) +
  geom_line(
    mapping = aes(group = 1)
  ) +
  geom_point() +
  geom_hline(
    yintercept = 0.1, 
    linewidth = 1, 
    linetype = "dotted", 
    alpha = 0.6, 
    color = "green"
  ) +
  facet_wrap(~ bacteria) +
  scale_y_log10() +
  theme(
    axis.text.x = element_text(
      angle = 45,
      vjust = 1,
      hjust = 1
    )
  )
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.2-1.png)<!-- -->

#### Visual 3 (Some variables)

In this visual you may show a *subset* of the variables (`penicillin`, `streptomycin`, `neomycin`, `gram`), but you must still show *all 16 bacteria*.

Note that your visual must be *qualitatively different* from *all* of your other visuals.

``` r
# graph 1 -- using shape
df_antibiotics |>
  ggplot(
    mapping = aes(
      x = penicillin,
      y = neomycin
    )
  ) +
  geom_point(
    mapping = aes(
      color = gram,
      shape = bacteria
    ),
    size = 4
  ) +
  scale_shape_manual(
    values = c(
      0, 1, 2, 3, 4, 5, 6, 7, 
      8, 9, 11, 12, 15, 16, 17, 18
    )
  ) +
  scale_x_log10() +
  scale_y_log10()
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.3-1.png)<!-- -->

``` r
# graph 2
df_antibiotics |>
  ggplot(
    mapping = aes(
      x = penicillin,
      y = neomycin
    )
  ) +
  geom_point(
    mapping = aes(
      color = gram
    ),
    size = 2
  ) +
  geom_text_repel(
    mapping = aes(
      label = bacteria
    ),
    size = 3,
    nudge_y = 0.3,
    nudge_x = -0.5
  ) +
  scale_x_log10() +
  scale_y_log10() +
  geom_hline(
    yintercept = 0.1, 
    linewidth = 1, 
    linetype = "dotted", 
    alpha = 0.6, 
    color = "green"
  ) +
  geom_vline(
    xintercept = 0.1, 
    linewidth = 1, 
    linetype = "dotted", 
    alpha = 0.6, 
    color = "green"
  )
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.3-2.png)<!-- -->

Note about this correction – ZDR recommended that I make another graph to address the errors, but keep my older graph because of all the time I had spent picking shapes that were visually distinct.

#### Visual 4 (Some variables)

In this visual you may show a *subset* of the variables (`penicillin`, `streptomycin`, `neomycin`, `gram`), but you must still show *all 16 bacteria*.

Note that your visual must be *qualitatively different* from *all* of your other visuals.

``` r
df_antibiotics |>
  pivot_longer(
    cols = c(penicillin, streptomycin, neomycin),
    names_to = "antibiotic",
    values_to = "effectiveness"
  ) |>
  mutate(bacteria = fct_reorder(bacteria, effectiveness)) |>
  ggplot(
    mapping = aes(
      x = bacteria,
      y = effectiveness,
      fill = antibiotic
    )
  ) +
  geom_bar(
    stat = "identity",
    position = position_dodge()
  ) +
  theme(
    axis.text.x = element_text(
      angle = 45, 
      vjust = 1, 
      hjust = 1,
      size = 8
    )
  ) +
  scale_y_log10() +
  geom_hline(
    yintercept = 0.1, 
    linewidth = 1, 
    linetype = "dotted", 
    alpha = 0.6, 
    color = "green"
  )
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.4-1.png)<!-- -->

#### Visual 5 (Some variables)

In this visual you may show a *subset* of the variables (`penicillin`, `streptomycin`, `neomycin`, `gram`), but you must still show *all 16 bacteria*.

Note that your visual must be *qualitatively different* from *all* of your other visuals.

``` r
df_antibiotics |>
  mutate(bacteria = fct_reorder(bacteria, penicillin)) |>
  ggplot(
    mapping = aes(
      x = bacteria,
      y = penicillin,
      fill = gram
    )
  ) +
  geom_col() +
  scale_y_log10() +
  theme(
    axis.text.x = element_text(
      angle = 45,
      vjust = 1,
      hjust = 1
    )
  ) +
  geom_hline(
    yintercept = 0.1, 
    linewidth = 1, 
    linetype = "dotted", 
    alpha = 0.6, 
    color = "green"
  )
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.5-1.png)<!-- -->

### **q2** Assess your visuals

There are **two questions** below; use your five visuals to help answer both Guiding Questions. Note that you must also identify which of your five visuals were most helpful in answering the questions.

*Hint 1*: It’s possible that *none* of your visuals is effective in answering the questions below. You may need to revise one or more of your visuals to answer the questions below!

*Hint 2*: It’s **highly unlikely** that the same visual is the most effective at helping answer both guiding questions. **Use this as an opportunity to think about why this is.**

#### Guiding Question 1

> How do the three antibiotics vary in their effectiveness against bacteria of different genera and Gram stain?

*Observations*:

What is your response to the question above? - [*Penicillin tended to be the most effective for Gram positive strains, but it was by far the least effective for Gram negative strains. Neomycin and streptomycin didn’t seem to be very effective in general, but when they were, it was more often for Gram positive bacteria. Effectiveness also varied a lot between different genera and between bacteria within the same Gram group.*]{.smallcaps}

Which of your visuals above (1 through 5) is **most effective** at helping to answer this question? - [*Visual 1*]{.smallcaps}

Why? - [*For visual 1, I separated the bacteria by Gram stain and used color to represent the MIC values for each antibiotic. This makes it easier to compare effectiveness between antibiotics, Gram stains, and the different bacteria. I also used a log scale to make the large range of values more readable.*]{.smallcaps}

#### Guiding Question 2

In 1974 *Diplococcus pneumoniae* was renamed *Streptococcus pneumoniae*, and in 1984 *Streptococcus fecalis* was renamed *Enterococcus fecalis* $$2$$.

> Why was *Diplococcus pneumoniae* ~~was~~ renamed *Streptococcus pneumoniae*?

*Observations*:

What is your response to the question above? - [*Diplococcus pneumoniae has similar patterns in effectiveness values to some of the Streptococcus strains, namely hemolyticus and viridans. Similar MIC values across bacteria might relate to them having similar biological structures. The strains may have been renamed because of their biological structures being more similar to other bacteria. This is consistent with the later reclassification as Streptococcus pneumoniae, although the antibiotic data alone can’t definitively prove why they were renamed. Similarly, Streptococcus fecalis has different patterns than the others in the Streptococcus genus.*]{.smallcaps}

Which of your visuals above (1 through 5) is **most effective** at helping to answer this question? - [Visual 2]{.smallcaps}

Why? - [The small plots ended up showing patterns that seemed to match up pretty well with the genera of the bacteria. For example, the Streptococcus strains had a v shape when plotting neomycin-penicillin-streptomycin. The Staphylococcus strains, on the other hand, tended to make a more flat line, with a slight slope up.]{.smallcaps}

# References

<!-- -------------------------------------------------- -->

$$1$$ Neomycin in skin infections: A new topical antibiotic with wide antibacterial range and rarely sensitizing. Scope. 1951;3(5):4-7.

$$2$$ Wainer and Lysen, “That’s Funny…” *American Scientist* (2009) [link](https://www.americanscientist.org/article/thats-funny)

------------------------------------------------------------------------

All issues addressed:

For point 1, redid the graph and made it into a geom_tile heatmap instead

For point 2, added labels directly on plot instead of using shapes with a side key

For point 3, redid the graph and made it into a bar chart instead

For point 4, sorted bacteria into different orders when appropriate

For point 5, added dotted lines to show the limit of effectiveness in most graphs

For point 6, described the effectiveness of neomycin and streptomycin differently

For point 7, added the bit about biological structures to the reasoning
