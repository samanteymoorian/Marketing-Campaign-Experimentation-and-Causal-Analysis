# Marketing Campaign Experimentation & Causal Impact Analysis

## 1. Project Overview

This project evaluates the effectiveness of two email marketing campaigns through A/B testing, statistical inference, and causal impact analysis using randomized experimental data from 64,000 customers.

The primary objective is to determine whether email marketing campaigns increase customer engagement, purchase conversion, and revenue, identify the most effective campaign, and investigate how treatment effects vary across customer segments.

### Key Results

- The men's email campaign increased purchase conversion by **118.84%** and website visits by **72.14%** relative to the control group.
- The women's email campaign increased purchase conversion by **54.33%** and website visits by **42.61%**.
- The men's and women's campaigns generated approximately **$0.77** and **$0.42** in incremental revenue per customer, respectively.
- The men's campaign achieved a **41.80% higher conversion rate** than the women's campaign.
- Customer-level segmentation revealed potential differences in campaign effectiveness based on customer tenure and historical spending.

## 2. Dataset

The analysis uses the [Hillstrom Email Marketing Dataset](https://www.tensorflow.org/datasets/catalog/hillstrom), which contains 64,000 customer observations and 12 original variables.

Customers were randomly assigned to three experimental groups, and their behavior was monitored over a two-week period following treatment assignment.

| Experimental Group | Description | Customers |
|---|---|---:|
| Control | No email | 21,306 |
| Treatment 1 | Men's merchandise email | 21,307 |
| Treatment 2 | Women's merchandise email | 21,387 |
| **Total** | | **64,000** |

### Customer Characteristics

The dataset includes historical customer information such as:

- Time since the most recent purchase.
- Historical spending and spending categories.
- Previous purchases of men's and women's merchandise.
- Geographic classification.
- New or existing customer status.
- Historical purchasing channels.

### Performance Metrics

- **Primary metric:** Purchase conversion rate.
- **Secondary metrics:** Website visit rate and revenue per customer.

## 3. Experimental Design and Statistical Power

A sample size and statistical power analysis was conducted to assess the requirements for designing a similar marketing experiment.

The following hypothetical planning parameters were considered:

| Parameter | Value |
|---|---:|
| Baseline conversion rate | 0.5% |
| Minimum Detectable Effect (MDE) | 0.2 percentage points |
| Target conversion rate | 0.7% |
| Significance level | 5% |
| Desired statistical power | 80% |
| Number of pairwise comparisons | 3 |
| Allocation ratio | 1:1:1 |

A Bonferroni correction was applied to the significance level for sample size planning to account for the three pairwise comparisons.

### Sample Size and Power Analysis Results

| Metric | Result |
|---|---:|
| Required customers per group | 31,002 |
| Required total sample size | 93,006 |
| Available total sample size | 64,000 |
| Estimated statistical power | 61.41% |

The results suggest that the available sample size may have limited statistical power for detecting small treatment effects of the specified magnitude. Larger treatment effects may still be detected with sufficient statistical power.

These parameters represent hypothetical experimental planning assumptions rather than the original experiment's design parameters.

## 4. Experiment Validation

Before evaluating campaign performance, the experimental groups were examined to identify potential allocation and covariate imbalances.

### 4.1. Sample Ratio Mismatch (SRM)

A chi-square goodness-of-fit test was conducted to determine whether the observed experimental group sizes differed significantly from the expected equal allocation.

| Metric | Result |
|---|---:|
| Chi-square statistic | 0.2025 |
| P-value | 0.9037 |
| Statistical significance | No |

The results provide no statistically significant evidence of a sample ratio mismatch.

### 4.2. Covariate Balance

Standardized Mean Differences (SMDs) were calculated to assess the balance of pre-treatment customer characteristics between each treatment group and the control group.

The maximum absolute SMD was **0.0164**, substantially below the commonly used reference threshold of 0.10.

![Covariate Balance](figures/covariate_balance.png)

Together, the SRM test and covariate balance analysis indicate that the experimental groups are well balanced with respect to group sizes and observed historical customer characteristics, supporting the validity of the randomized experimental design.

## 5. A/B Testing and Statistical Inference

### 5.1. Campaign Performance

The performance of each experimental group was evaluated using purchase conversion, website visits, and revenue per customer.

| Metric | Control | Men's Email | Women's Email |
|---|---:|---:|---:|
| Customers | 21,306 | 21,307 | 21,387 |
| Website visits | 2,262 | 3,894 | 3,238 |
| Purchases | 122 | 267 | 189 |
| Visit rate | 10.62% | **18.28%** | 15.14% |
| Conversion rate | 0.57% | **1.25%** | 0.88% |
| Revenue per customer | $0.6528 | **$1.4226** | $1.0772 |

![Conversion Rate by Email Campaign](figures/conversion_rate.png)

The men's email campaign achieved the highest performance across all three business metrics, followed by the women's email campaign and the control group.

### 5.2. Pairwise Hypothesis Testing

Two-proportion Z-tests were conducted to evaluate differences in conversion and website visit rates across the experimental groups.

Three pairwise comparisons were considered for each outcome:

- Men's email vs. control.
- Women's email vs. control.
- Men's email vs. women's email.

Absolute treatment effects, relative improvements, p-values, and 95% confidence intervals were calculated for each comparison.

### Conversion Rate Results

| Comparison | Absolute Lift | Relative Lift | 95% Confidence Interval |
|---|---:|---:|---:|
| Men's email vs. control | +0.68 pp | **+118.84%** | [0.50, 0.86] pp |
| Women's email vs. control | +0.31 pp | +54.33% | [0.15, 0.47] pp |
| Men's email vs. women's email | +0.37 pp | +41.80% | [0.17, 0.57] pp |

*pp: percentage points.*

![Conversion Treatment Effects](figures/conversion_confidence_intervals.png)

All three confidence intervals exclude zero, indicating positive conversion differences in each comparison.

The men's email campaign more than doubled the conversion rate compared with the control group and achieved a substantially higher conversion rate than the women's campaign.

### Website Visit Rate Results

| Comparison | Absolute Lift | Relative Lift |
|---|---:|---:|
| Men's email vs. control | +7.66 pp | **+72.14%** |
| Women's email vs. control | +4.52 pp | +42.61% |
| Men's email vs. women's email | +3.14 pp | +20.71% |

All conversion and website visit comparisons are statistically significant, including under a conservative Bonferroni significance threshold.

The reported confidence intervals are individual, unadjusted 95% confidence intervals.

## 6. Revenue Impact Analysis

While higher conversion rates indicate improved purchase behavior, they do not necessarily translate into proportional revenue improvements.

Therefore, revenue per customer was evaluated separately using Welch's two-sample t-test. This approach does not require equal population variances and is appropriate for comparing mean customer spending across the large experimental groups.

The Holm correction was applied to account for multiple pairwise revenue comparisons.

![Revenue per Customer](figures/revenue_per_customer.png)

### Revenue Treatment Effects

| Comparison | Incremental Revenue per Customer | 95% Confidence Interval | Significant After Holm Correction |
|---|---:|---:|---|
| Men's email vs. control | **+$0.7698** | [$0.4851, $1.0545] | Yes |
| Women's email vs. control | +$0.4244 | [$0.1690, $0.6799] | Yes |
| Men's email vs. women's email | +$0.3454 | [$0.0326, $0.6583] | Yes |

Both email campaigns generated statistically significant increases in revenue per customer relative to the control group.

The men's email campaign generated approximately **81% more incremental revenue** than the women's campaign relative to the no-email baseline.

### Potential Business Impact

For a hypothetical marketing campaign targeting 100,000 comparable customers, the estimated incremental revenue would be:

| Campaign | Estimated Incremental Revenue |
|---|---:|
| Men's email | **$76,980** |
| Women's email | $42,440 |
| Additional revenue from selecting the men's campaign | **$34,540** |

These estimates assume that the observed treatment effects generalize to a comparable customer population under similar campaign conditions.

Campaign costs and product margins are unavailable; therefore, these estimates represent incremental revenue rather than incremental profit.

## 7. Causal Impact Analysis

### 7.1. Average Treatment Effects (ATE)

Since treatment assignments were randomized, differences in average outcomes between the treatment and control groups can be used to estimate causal treatment effects, assuming the randomized design was maintained and there was no interference between customers.

The estimated average treatment effects are summarized below.

| Outcome | Men's Email | Women's Email |
|---|---:|---:|
| Purchase conversion | +0.68 pp | +0.31 pp |
| Website visits | +7.66 pp | +4.52 pp |
| Revenue per customer | +$0.7698 | +$0.4244 |

The results consistently favor the men's email campaign across all evaluated outcomes.

### 7.2. Heterogeneous Treatment Effects

Although the overall results favor the men's campaign, its effectiveness may vary across customer segments. An exploratory subgroup analysis was conducted to investigate differences in treatment effects based on historical customer characteristics.

#### 7.2.1. Treatment Effects by Customer Type

Customers were divided into new and existing customer segments.

| Customer Type | Men's Email Conversion Lift | Women's Email Conversion Lift |
|---|---:|---:|
| Existing customers | +0.62 pp | +0.09 pp |
| New customers | +0.74 pp | +0.53 pp |

![Treatment Effects by Customer Type](figures/customer_type_effects.png)

The men's campaign generated positive estimated conversion effects for both customer groups.

The women's campaign exhibited greater variation, with a substantially higher estimated conversion lift among new customers than among existing customers.

#### 7.2.2. Treatment Effects by Historical Spending

Customers were also segmented according to their historical spending to investigate whether campaign effectiveness varies across spending categories.

![Treatment Effects by Historical Spending](figures/historical_spending_effects.png)

The men's email campaign generated positive estimated conversion effects across all seven historical spending categories. The largest observed improvement was **2.00 percentage points** among customers who previously spent between $750 and $1,000.

The women's campaign exhibited greater variation, including negative estimated effects in some middle-spending categories and stronger positive effects in certain higher-spending categories.

These findings suggest potential opportunities for customer-specific marketing strategies. However, subgroup sample sizes vary substantially, and differences in treatment effects across segments have not been formally tested for statistical significance. Therefore, the subgroup findings should be considered exploratory.

## 8. Business Conclusions and Recommendations

The experimental results demonstrate that both email marketing campaigns improved customer engagement, purchase conversion, and revenue relative to sending no email.

The men's merchandise email campaign achieved the strongest overall performance, with a 118.84% relative increase in conversion and approximately $0.77 in incremental revenue per customer.

Based on the results, the following recommendations are proposed:

- **Campaign selection:** Prioritize the men's merchandise email for a similar broad marketing campaign, subject to campaign costs and profitability considerations.
- **Customer segmentation:** Conduct additional targeted experiments to investigate whether alternative campaign strategies are more effective for specific customer segments.
- **Financial evaluation:** Incorporate campaign delivery costs, product margins, and incremental profit into future marketing decisions.
- **Future experimental design:** Use historical conversion rates, business-relevant minimum detectable effects, and statistical power calculations to determine appropriate sample sizes before launching new experiments.

## 9. Limitations

- The analysis relies on a historical marketing experiment and may not fully reflect current customer behavior.
- Customer outcomes were monitored over a two-week period, limiting the analysis of long-term retention and customer lifetime value.
- The relatively low conversion rate limits the statistical power available for detecting small treatment effects.
- The heterogeneous treatment effect analysis is exploratory and does not establish statistically significant differences between customer segments.
- Campaign costs and product margins are unavailable, preventing a comprehensive profitability analysis.
- Revenue projections assume that the estimated treatment effects generalize to future customer populations.

## 10. Technologies and Methodologies

### Technologies

- Python
- pandas
- NumPy
- SciPy
- statsmodels
- Matplotlib
- Jupyter Notebook

### Methodologies

- Exploratory Data Analysis (EDA)
- Experimental Design
- A/B/n Testing
- Statistical Power and Sample Size Analysis
- Minimum Detectable Effect (MDE)
- Sample Ratio Mismatch (SRM)
- Covariate Balance Analysis
- Standardized Mean Difference (SMD)
- Two-Proportion Z-Tests
- Welch's Two-Sample t-Test
- Bonferroni and Holm Corrections
- Confidence Interval Estimation
- Average Treatment Effect (ATE)
- Heterogeneous Treatment Effect Analysis

## 11. Repository Structure

- `Marketing-Campaign-Experimentation-and-Causal-Analysis.ipynb` — Complete experimental analysis, statistical methodology, visualizations, and results.
- `figures/` — Visualizations of experimental validation, campaign performance, confidence intervals, and heterogeneous treatment effects.
- `README.md` — Project overview, methodology, key findings, and business recommendations.

## 12. Running the Project

Install the required Python libraries:

`pip install pandas numpy scipy statsmodels matplotlib jupyter`

Open and execute the [Jupyter Notebook](Marketing-Campaign-Experimentation-and-Causal-Analysis.ipynb).

The dataset is loaded directly from its online source within the notebook, so a separate local dataset download is not required when the source is accessible.

