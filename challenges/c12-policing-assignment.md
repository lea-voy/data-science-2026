Massachusetts Highway Stops
================
(Your name here)
2020-

- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Setup](#setup)
  - [**q1** Go to the Stanford Open Policing Project page and download
    the Massachusetts State Police records in `Rds` format. Move the
    data to your `data` folder and match the `filename` to load the
    data.](#q1-go-to-the-stanford-open-policing-project-page-and-download-the-massachusetts-state-police-records-in-rds-format-move-the-data-to-your-data-folder-and-match-the-filename-to-load-the-data)
- [EDA](#eda)
  - [**q2** Do your “first checks” on the dataset. What are the basic
    facts about this
    dataset?](#q2-do-your-first-checks-on-the-dataset-what-are-the-basic-facts-about-this-dataset)
  - [**q3** Check the set of factor levels for `subject_race` and
    `raw_Race`. What do you note about overlap / difference between the
    two
    sets?](#q3-check-the-set-of-factor-levels-for-subject_race-and-raw_race-what-do-you-note-about-overlap--difference-between-the-two-sets)
  - [**q4** Check whether `subject_race` and `raw_Race` match for a
    large fraction of cases. Which of the two hypotheses above is most
    likely, based on your
    results?](#q4-check-whether-subject_race-and-raw_race-match-for-a-large-fraction-of-cases-which-of-the-two-hypotheses-above-is-most-likely-based-on-your-results)
  - [Vis](#vis)
    - [**q5** Compare the *arrest rate*—the fraction of total cases in
      which the subject was arrested—across different factors. Create as
      many visuals (or tables) as you need, but make sure to check the
      trends across all of the `subject` variables. Answer the questions
      under *observations*
      below.](#q5-compare-the-arrest-ratethe-fraction-of-total-cases-in-which-the-subject-was-arrestedacross-different-factors-create-as-many-visuals-or-tables-as-you-need-but-make-sure-to-check-the-trends-across-all-of-the-subject-variables-answer-the-questions-under-observations-below)
- [Modeling](#modeling)
  - [**q6** Run the following code and interpret the regression
    coefficients. Answer the the questions under *observations*
    below.](#q6-run-the-following-code-and-interpret-the-regression-coefficients-answer-the-the-questions-under-observations-below)
  - [**q7** Re-fit the logistic regression from q6 setting `"white"` as
    the reference level for `subject_race`. Interpret the the model
    terms and answer the questions
    below.](#q7-re-fit-the-logistic-regression-from-q6-setting-white-as-the-reference-level-for-subject_race-interpret-the-the-model-terms-and-answer-the-questions-below)
  - [**q8** Re-fit the model using a factor indicating the presence of
    contraband in the subject’s vehicle. Answer the questions under
    *observations*
    below.](#q8-re-fit-the-model-using-a-factor-indicating-the-presence-of-contraband-in-the-subjects-vehicle-answer-the-questions-under-observations-below)
  - [**q9** Go deeper: Pose at least one more question about the data
    and fit at least one more model in support of answering that
    question.](#q9-go-deeper-pose-at-least-one-more-question-about-the-data-and-fit-at-least-one-more-model-in-support-of-answering-that-question)
  - [Further Reading](#further-reading)

*Purpose*: In this last challenge we’ll focus on using logistic
regression to study a large, complicated dataset. Interpreting the
results of a model can be challenging—both in terms of the statistics
and the real-world reasoning—so we’ll get some practice in this
challenge.

<!-- include-rubric -->

# Grading Rubric

<!-- -------------------------------------------------- -->

Unlike exercises, **challenges will be graded**. The following rubrics
define how you will be graded, both on an individual and team basis.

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

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

*Background*: We’ll study data from the [Stanford Open Policing
Project](https://openpolicing.stanford.edu/data/), specifically their
dataset on Massachusetts State Patrol police stops.

``` r
library(tidyverse)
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

``` r
library(broom)
```

# Setup

<!-- -------------------------------------------------- -->

### **q1** Go to the [Stanford Open Policing Project](https://openpolicing.stanford.edu/data/) page and download the Massachusetts State Police records in `Rds` format. Move the data to your `data` folder and match the `filename` to load the data.

*Note*: An `Rds` file is an R-specific file format. The function
`readRDS` will read these files.

``` r
## TODO: Download the data, move to your data folder, and load it
filename <- '~/Data Science/data-science-2026/challenges/data/yg821jf8611_ma_statewide_2020_04_01.rds'
df_data <- readRDS(filename)

## print(df_data)
glimpse(df_data)
```

    ## Rows: 3,416,238
    ## Columns: 24
    ## $ raw_row_number             <chr> "1", "2", "3", "4", "5", "6", "7", "8", "9"…
    ## $ date                       <date> 2007-06-06, 2007-06-07, 2007-06-07, 2007-0…
    ## $ location                   <chr> "MIDDLEBOROUGH", "SEEKONK", "MEDFORD", "MED…
    ## $ county_name                <chr> "Plymouth County", "Bristol County", "Middl…
    ## $ subject_age                <int> 33, 36, 56, 37, 22, 34, 54, 31, 21, 56, 56,…
    ## $ subject_race               <fct> white, white, white, white, hispanic, white…
    ## $ subject_sex                <fct> male, male, female, male, female, male, mal…
    ## $ type                       <fct> vehicular, vehicular, vehicular, vehicular,…
    ## $ arrest_made                <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ citation_issued            <lgl> TRUE, FALSE, FALSE, FALSE, TRUE, TRUE, TRUE…
    ## $ warning_issued             <lgl> FALSE, TRUE, TRUE, TRUE, FALSE, FALSE, FALS…
    ## $ outcome                    <fct> citation, warning, warning, warning, citati…
    ## $ contraband_found           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_drugs           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_weapons         <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_alcohol         <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ contraband_other           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ frisk_performed            <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ search_conducted           <lgl> FALSE, TRUE, FALSE, FALSE, FALSE, FALSE, FA…
    ## $ search_basis               <fct> NA, other, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ reason_for_stop            <chr> "Speed", NA, NA, NA, NA, "Speed", NA, NA, N…
    ## $ vehicle_type               <chr> "Passenger", "Commercial", "Passenger", "Co…
    ## $ vehicle_registration_state <fct> MA, MA, MA, MA, MA, MA, MA, MA, MA, MA, MA,…
    ## $ raw_Race                   <chr> "White", "White", "White", "White", "Hispan…

``` r
summary(df_data)
```

    ##    raw_row_number         date                 location      
    ##  Length   :3416238   Min.   :2007-01-01   Length   :3416238  
    ##  N.unique :3416238   1st Qu.:2009-04-22   N.unique :    350  
    ##  N.blank  :      0   Median :2011-07-08   N.blank  :      0  
    ##  Min.nchar:      1   Mean   :2011-07-16   Min.nchar:      3  
    ##  Max.nchar:      7   3rd Qu.:2013-08-27   Max.nchar:     18  
    ##                      Max.   :2015-12-31   NAs      :   6666  
    ##                                                              
    ##     county_name       subject_age                     subject_race    
    ##  Length   :3416238   Min.   :10.00    asian/pacific islander: 166842  
    ##  N.unique :     14   1st Qu.:25.00    black                 : 351610  
    ##  N.blank  :      0   Median :34.00    hispanic              : 338317  
    ##  Min.nchar:     12   Mean   :36.47    white                 :2529780  
    ##  Max.nchar:     17   3rd Qu.:46.00    other                 :  11008  
    ##  NAs      :   6666   Max.   :94.00    unknown               :  17017  
    ##                      NAs    :158006   NAs                   :   1664  
    ##  subject_sex              type         arrest_made     citation_issued
    ##  male  :2362238   pedestrian:      0   Mode :logical   Mode :logical  
    ##  female:1038377   vehicular :3416238   FALSE:3323303   FALSE:1244039  
    ##  NAs   :  15623                        TRUE :92019     TRUE :2171283  
    ##                                        NAs  :916       NAs  :916      
    ##                                                                       
    ##                                                                       
    ##                                                                       
    ##  warning_issued      outcome        contraband_found contraband_drugs
    ##  Mode :logical   warning :1146078   Mode :logical    Mode :logical   
    ##  FALSE:2269244   citation:2171283   FALSE:28256      FALSE:36296     
    ##  TRUE :1146078   summons :      0   TRUE :27474      TRUE :19434     
    ##  NAs  :916       arrest  :  92019   NAs  :3360508    NAs  :3360508   
    ##                  NAs     :   6858                                    
    ##                                                                      
    ##                                                                      
    ##  contraband_weapons contraband_alcohol contraband_other frisk_performed
    ##  Mode :logical      Mode :logical      Mode :logical    Mode :logical  
    ##  FALSE:53237        FALSE:3400070      FALSE:51708      FALSE:51029    
    ##  TRUE :2493         TRUE :16168        TRUE :4022       TRUE :3602     
    ##  NAs  :3360508                         NAs  :3360508    NAs  :3361607  
    ##                                                                        
    ##                                                                        
    ##                                                                        
    ##  search_conducted         search_basis      reason_for_stop   
    ##  Mode :logical    k9            :      0   Length   :3416238  
    ##  FALSE:3360508    plain view    :      0   N.unique :      7  
    ##  TRUE :55730      consent       :   6903   N.blank  :      0  
    ##                   probable cause:  25898   Min.nchar:      5  
    ##                   other         :  18228   Max.nchar:     24  
    ##                   NAs           :3365209   NAs      :1659589  
    ##                                                               
    ##     vehicle_type     vehicle_registration_state      raw_Race      
    ##  Length   :3416238   MA     :3053713            Length   :3416238  
    ##  N.unique :      7   CT     :  82906            N.unique :      8  
    ##  N.blank  :      0   NY     :  69059            N.blank  :      0  
    ##  Min.nchar:      2   NH     :  51514            Min.nchar:      1  
    ##  Max.nchar:     11   RI     :  39375            Max.nchar:     45  
    ##  NAs      :   4963   (Other): 109857            NAs      :   1664  
    ##                      NAs    :   9814

# EDA

<!-- -------------------------------------------------- -->

### **q2** Do your “first checks” on the dataset. What are the basic facts about this dataset?

**Observations**:

- This is a huge dataset, with over 3 million rows
- Each row is a different recorded police stop
- There are 24 columns: the chr `raw_row_number`, the date (I didn’t
  know that was a variable type) `date`, the chr `location`, the chr
  `county_name`, the int `subject_age`, the fct `subject_race`, the fct
  `subject_sex`, the fct `type`, the lgl `arrest_made`, the lgl
  `citation_issued`, the lgl `warning_issued`, the fct `outcome`, the
  lgl `contraband_found`, the lgl `contraband_drugs`, the lgl
  `contraband_weapons`, the lgl `contraband_alcohol`, the lgl
  `contraband_other`, the lgl `frisk_performed`, the lgl
  `search_conducted`, the fct `search_basis`, the chr `reason_for_stop`,
  the chr `vehicle_type`, the fct `vehicle_registration_state`, and the
  chr `raw_Race`
- The data spans 9 years, from 1/1/2007 to 12/31/2015

Note that we have both a `subject_race` and `race_Raw` column. There are
a few possibilities as to what `race_Raw` represents:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

Let’s try to distinguish between these two possibilities.

### **q3** Check the set of factor levels for `subject_race` and `raw_Race`. What do you note about overlap / difference between the two sets?

``` r
## TODO: Determine the factor levels for subject_race and raw_Race
unique(df_data$raw_Race)
```

    ## [1] "White"                                        
    ## [2] "Hispanic"                                     
    ## [3] "Black"                                        
    ## [4] "Asian or Pacific Islander"                    
    ## [5] "Middle Eastern or East Indian (South Asian)"  
    ## [6] "American Indian or Alaskan Native"            
    ## [7] NA                                             
    ## [8] "None - for no operator present citations only"
    ## [9] "A"

``` r
levels(df_data$subject_race)
```

    ## [1] "asian/pacific islander" "black"                  "hispanic"              
    ## [4] "white"                  "other"                  "unknown"

**Observations**:

- What are the unique values for `subject_race`?
  - `subject_race` has “asian/pacific islander”, “black”, “hispanic”,
    “white”, “other”, and “unknown”
- What are the unique values for `raw_Race`?
  - `raw_Race` has “White”, “Hispanic”, “Black”, “Asian or Pacific
    Islander”, “Middle Eastern or East Indian (South Asian)”, “American
    Indian or Alaskan Native”, NA, “None - for no operator present
    citations only”, and “A”
- What is the overlap between the two sets?
  - While different in capitalization, both sets contained white,
    hispanic, black, and asian/pacific islander
- What is the difference between the two sets?
  - `raw_Race` had more specific categories, such as “middle eastern or
    east indian (south asian)”, “american indian or alaskan native”,
    “NA”, “None”, and “A”(???), while `subject_race` had “other” and
    “unknown”

### **q4** Check whether `subject_race` and `raw_Race` match for a large fraction of cases. Which of the two hypotheses above is most likely, based on your results?

*Note*: Just to be clear, I’m *not* asking you to do a *statistical*
hypothesis test.

``` r
## TODO: Devise your own way to test the hypothesis posed above.
df_data |>
  mutate(
    match = (subject_race == str_to_lower(raw_Race))
  ) |>
  summarize(
    match_rate = mean(match, na.rm = TRUE)
  )
```

    ## # A tibble: 1 × 1
    ##   match_rate
    ##        <dbl>
    ## 1      0.943

``` r
df_data |>
  count(subject_race, raw_Race, sort = TRUE)
```

    ## # A tibble: 9 × 3
    ##   subject_race           raw_Race                                            n
    ##   <fct>                  <chr>                                           <int>
    ## 1 white                  White                                         2529780
    ## 2 black                  Black                                          351610
    ## 3 hispanic               Hispanic                                       338317
    ## 4 asian/pacific islander Asian or Pacific Islander                      102292
    ## 5 asian/pacific islander Middle Eastern or East Indian (South Asian)     64550
    ## 6 unknown                None - for no operator present citations only   17017
    ## 7 other                  American Indian or Alaskan Native               11006
    ## 8 <NA>                   <NA>                                             1664
    ## 9 other                  A                                                   2

**Observations**

Between the two hypotheses:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

which is most plausible, based on your results?

- I don’t think `race_Raw` is the race of the officer because it’s
  usually the same race as in `subject_race`, so I guess it’s an
  “unprocessed” version??

## Vis

<!-- ------------------------- -->

### **q5** Compare the *arrest rate*—the fraction of total cases in which the subject was arrested—across different factors. Create as many visuals (or tables) as you need, but make sure to check the trends across all of the `subject` variables. Answer the questions under *observations* below.

(Note: Create as many chunks and visuals as you need)

``` r
df_q5_age <- df_data |>
  group_by(subject_age) |>
  summarize(
    arrest_rate = mean(arrest_made, na.rm = TRUE),
    n_valid = sum(!is.na(arrest_made))
  )
df_q5_age
```

    ## # A tibble: 86 × 3
    ##    subject_age arrest_rate n_valid
    ##          <int>       <dbl>   <int>
    ##  1          10     0.00251     398
    ##  2          11     0.00252     397
    ##  3          12     0.0115      262
    ##  4          13     0.0291      206
    ##  5          14     0.0490      306
    ##  6          15     0.0928      474
    ##  7          16     0.0512     2049
    ##  8          17     0.0193    17512
    ##  9          18     0.0192    48905
    ## 10          19     0.0201    83058
    ## # ℹ 76 more rows

``` r
df_q5_age |>
  ggplot(aes(x = subject_age, y = arrest_rate)) +
  geom_point() +
  geom_line()
```

    ## Warning: Removed 1 row containing missing values or values outside the scale range
    ## (`geom_point()`).

    ## Warning: Removed 1 row containing missing values or values outside the scale range
    ## (`geom_line()`).

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-1-1.png)<!-- -->

``` r
df_q5_sex <- df_data |>
  group_by(subject_sex) |>
  summarize(
    arrest_rate = mean(arrest_made, na.rm = TRUE),
    n_valid = sum(!is.na(arrest_made))
  )
df_q5_sex
```

    ## # A tibble: 3 × 3
    ##   subject_sex arrest_rate n_valid
    ##   <fct>             <dbl>   <int>
    ## 1 male            0.0321  2361589
    ## 2 female          0.0154  1038114
    ## 3 <NA>            0.00602   15619

``` r
df_q5_sex |>
  ggplot(aes(x = subject_sex, y = arrest_rate)) +
  geom_col()
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-1-2.png)<!-- -->

``` r
df_q5_race <- df_data |>
  group_by(subject_race) |>
  summarize(
    arrest_rate = mean(arrest_made, na.rm = TRUE),
    n_valid = sum(!is.na(arrest_made))
  )
df_q5_race
```

    ## # A tibble: 7 × 3
    ##   subject_race           arrest_rate n_valid
    ##   <fct>                        <dbl>   <int>
    ## 1 asian/pacific islander     0.0165   166794
    ## 2 black                      0.0348   351536
    ## 3 hispanic                   0.0594   338213
    ## 4 white                      0.0224  2529107
    ## 5 other                      0.0282    11000
    ## 6 unknown                    0.00406   17013
    ## 7 <NA>                       0.0253     1659

``` r
df_q5_race |>
  ggplot(aes(x = subject_race, y = arrest_rate)) +
  geom_col()
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-1-3.png)<!-- -->

**Observations**:

- How does `arrest_rate` tend to vary with `subject_age`?
  - At the very youngest ages (10-16), there are larger spikes in arrest
    rates, potentially due to the many fewer recorded cases (as in the
    smaller sample size makes the estimate less precise)
  - In the range of 17-28 years old, the arrest rate slowly increases
    with age
  - Between 29 and 78, the arrest rate tends to slowly decrease with age
    (with some exceptions)
  - For the ages after 80, the arrest rate tends to fluctuate a lot,
    again potentially due to the many fewer recorded cases
- How does `arrest_rate` tend to vary with `subject_sex`?
  - The arrest rate is much higher for males than for the other groups;
    nearly triple that of females and more than 5 times the arrest rate
    of the people whose sex wasn’t recorded
  - Females have nearly triple the arrest rate of the people whose sex
    wasn’t recorded
- How does `arrest_rate` tend to vary with `subject_race`?
  - The arrest rate is by far the highest for hispanic people, having
    over double of what any other races (except for black) have
  - The arrest rate is second highest for black people, followed by
    “other” and “NA” (which I know is not a real race category but want
    to mention anyways)
  - Asian/pacific islanders have the lowest arrest rate (not counting
    the “unknown”)

# Modeling

<!-- -------------------------------------------------- -->

We’re going to use a model to study the relationship between `subject`
factors and arrest rate, but first we need to understand a bit more
about *dummy variables*

### **q6** Run the following code and interpret the regression coefficients. Answer the the questions under *observations* below.

``` r
## NOTE: No need to edit; inspect the estimated model terms.
fit_q6 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q6 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.67    0.0132      -202.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_racehispanic   0.513   0.0119        43.3 0        
    ## 4 subject_racewhite     -0.380   0.0103       -37.0 3.12e-299
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` levels are included in fitting the model?
  - The races of white, black, and hispanic were included in fitting
- Which `subject_race` levels have terms in the model?
  - Only the races of white and hispanic have terms listed

You should find that each factor in the model has a level *missing* in
its set of terms. This is because R represents factors against a
*reference level*: The model treats one factor level as “default”, and
each factor model term represents a change from that “default” behavior.
For instance, the model above treats `subject_sex==male` as the
reference level, so the `subject_sexfemale` term represents the *change
in probability* of arrest due to a person being female (rather than
male).

The this reference level approach to coding factors is necessary for
[technical
reasons](https://www.andrew.cmu.edu/user/achoulde/94842/lectures/lecture10/lecture10-94842.html#why-is-one-of-the-levels-missing-in-the-regression),
but it complicates interpreting the model results. For instance; if we
want to compare two levels, neither of which are the reference level, we
have to consider the difference in their model coefficients. But if we
want to compare all levels against one “baseline” level, then we can
relevel the data to facilitate this comparison.

By default `glm` uses the first factor level present as the reference
level. Therefore we can use
`mutate(factor = fct_relevel(factor, "desired_level"))` to set our
`"desired_level"` as the reference factor.

### **q7** Re-fit the logistic regression from q6 setting `"white"` as the reference level for `subject_race`. Interpret the the model terms and answer the questions below.

``` r
## TODO: Re-fit the logistic regression, but set "white" as the reference
## level for subject_race
fit_q7 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ) |>
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )

fit_q7 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -3.05    0.0109      -279.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_raceblack      0.380   0.0103        37.0 3.12e-299
    ## 4 subject_racehispanic   0.893   0.00859      104.  0        
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` level has the highest probability of being
  arrested, according to this model? Which has the lowest probability?
  - According to this model, hispanic people have the highest
    probability of being arrested, and white people the lowest, when
    controlling for age and sex
- What could explain this difference in probabilities of arrest across
  race? List **multiple** possibilities.
  - These rates could be influenced by any potential biases of officers
    who could be more likely to arrest people of certain races
  - It could be also be influenced by bias because we’re only looking at
    arrest rates among people who were *chosen* to be stopped, not the
    whole population
- Look at the set of variables in the dataset; do any of the columns
  relate to a potential explanation you listed?
  - The `reason_for_stop` variable may give some insight as to how/why
    different people tended to be stopped, to see if there is any sort
    of association between race and treatment
  - The `search_basis` variable is the same idea; we could see if there
    are patterns with the reasoning provided for the search based on
    race
  - The `frisk_performed` variable is the same idea again; we could see
    if there was a tendency to frisk certain races more

One way we can explain differential arrest rates is to include some
measure indicating the presence of an arrestable offense. We’ll do this
in a particular way in the next task.

### **q8** Re-fit the model using a factor indicating the presence of contraband in the subject’s vehicle. Answer the questions under *observations* below.

``` r
## TODO: Repeat the modeling above, but control for whether contraband was found
## during the police stop
fit_q8 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex + contraband_found,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ) |>
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )

fit_q8 %>% tidy()
```

    ## # A tibble: 6 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -1.72    0.0339      -50.8  0        
    ## 2 subject_age            0.0225  0.000866     26.0  2.19e-149
    ## 3 subject_raceblack     -0.0511  0.0270       -1.90 5.80e-  2
    ## 4 subject_racehispanic   0.221   0.0237        9.31 1.32e- 20
    ## 5 subject_sexfemale     -0.306   0.0257      -11.9  1.06e- 32
    ## 6 contraband_foundTRUE   0.609   0.0192       31.7  4.29e-221

**Observations**:

- How does controlling for found contraband affect the `subject_race`
  terms in the model?
  - The estimate for the subject’s race being black went from 0.38 to
    -0.05, while the estimate for the race being hispanic went from 0.89
    to 0.22
  - Both of the estimates moving much closer to 0 suggests that the
    estimated differences in arrest probability are smaller when
    accounting for whether contraband was found
- What does the *finding of contraband* tell us about the stop? What
  does it *not* tell us about the stop?
  - Finding contraband provides possible evidence that could be used for
    an arrest, but doesn’t necessarily *confirm* why the subject was
    arrested
  - Finding contraband also does not tell us whether subjects of
    different races were equally likely to be searched in the first
    place

### **q9** Go deeper: Pose at least one more question about the data and fit at least one more model in support of answering that question.

``` r
fit_q9 <-
  glm(
    formula = search_conducted ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(search_conducted),
        subject_race %in% c("white", "black", "hispanic")
      ) |>
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )

fit_q9 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.76    0.0141      -195.  0        
    ## 2 subject_age           -0.0379  0.000406     -93.2 0        
    ## 3 subject_raceblack      0.460   0.0124        37.1 2.50e-301
    ## 4 subject_racehispanic   0.685   0.0113        60.8 0        
    ## 5 subject_sexfemale     -0.729   0.0114       -63.8 0

**Observations**:

- Does the probability of being searched during a police stop vary by
  race when controlling for age and sex?
- The estimate for age being -0.038 implies that older subject are less
  likely to be searched
- The estimate for the race being black being 0.46 implies that they had
  a higher probability to be searched than white people
- The estimate for the race being hispanic being 0.69 implies that they
  had even higher of a probability to be searched than white people
- The estimate for females being -0.73 implies that women were much less
  likely to be searched
- Hispanic subjects have the highest probability of being searched,
  followed by black subjects and then white ones, when controlling for
  age and sex
- Both race estimates were statistically significant, with p-values much
  smaller than 0.05
- This suggests that there is an association between race and
  probability of being searched, which is relevant to the questions in
  Q8
- However, this doesn’t necessarily confirm bias from the officers,
  since other factors were not controlled for

## Further Reading

<!-- -------------------------------------------------- -->

- Stanford Open Policing Project
  [findings](https://openpolicing.stanford.edu/findings/).
