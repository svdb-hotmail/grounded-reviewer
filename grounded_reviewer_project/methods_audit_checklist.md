# Methods Audit Checklist

## General Experimental Design
- Objective/primary endpoint stated
- Inclusion/exclusion criteria
- Sample size rationale or power analysis
- Randomization
- Blinding
- Pre-registration or protocol reference
- Handling of missing data
- Multiple comparisons control
- Effect sizes and uncertainty (confidence intervals)
- Adverse events/harms tracked (if human/animal)

## Statistics
- Test appropriateness (assumptions stated/checked)
- One-tailed vs two-tailed justified
- p-values alongside effect sizes/CI
- Model diagnostics / residuals
- Data leakage or peeking avoided

## Computational / ML
- Train/validation/test split with leakage check
- Baselines defined and competitive
- Hyperparameter selection procedure
- External validation / out-of-distribution test
- Ablations / sensitivity analyses
- Metric choice appropriate to task
- Reproducibility assets: code, environment, seeds, data access

## Measurement & Materials
- Instrument calibration
- Reagent/catalog numbers
- Versioning of datasets/software
- Ethics approvals and consent (IRB/IACUC/etc.)
