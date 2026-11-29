# REE Margin Calculator

A web calculator for resting energy expenditure (REE). It gives the estimate of three predictive equations, each with its 95% margin for the individual and a traffic light that tells whether the person resembles the sample the equation was built from.

**Use it here:** https://gonzalezhenriquez-hue.github.io/ree-calculator/

## What it does

- Input: sex, age (18 to 100 years), weight, height and, optionally, an activity factor (1.6 by default).
- For each equation (Harris-Benedict, Mifflin-St Jeor and Oxford) it returns the estimate plus or minus its 95% margin, at rest and with the activity factor, and the probability that true REE lies within 10% of the estimate.
- The compatibility light is green when the person resembles the sample the equation was built from, amber at the edge of that sample and red outside it. With a red light the equation is being extrapolated and measuring REE by indirect calorimetry is preferable.
- For one equation with a green light, the interval is also stated in words.
- English and Spanish. It runs in the browser and nothing you enter is stored or sent.

## How it works

The margin is the half-width of the 95% prediction interval for a new person, t × residual standard deviation × √(1 + 1/n). It is computed from the individual records for Harris-Benedict and from the published summary statistics for Mifflin-St Jeor and Oxford. The light compares the Mahalanobis distance from the person to the centre of the derivation sample with the 0.95 and 0.99 quantiles of its distribution. The methods and their checks are described in the article cited below.

## Files

`index.html` is the whole calculator in a single file, with no external dependencies. To use it offline, download it and open it in a browser.

## Sources

1. Harris JA, Benedict FG. A biometric study of basal metabolism in man. Carnegie Institution of Washington; 1919. Individual data: https://doi.org/10.5281/zenodo.24138593
2. Mifflin MD, St Jeor ST, et al. Am J Clin Nutr. 1990;51:241-7. https://doi.org/10.1093/ajcn/51.2.241
3. Henry CJK. Basal metabolic rate studies in humans: measurement and development of new equations. Public Health Nutr. 2005;8:1133-52. https://doi.org/10.1079/PHN2005801
4. EFSA NDA Panel. Scientific opinion on dietary reference values for energy. EFSA J. 2013;11(1):3005. https://doi.org/10.2903/j.efsa.2013.3005

## How to cite

González-Henríquez JJ. What resting energy expenditure equations do not say: prediction intervals and a compatibility check (manuscript in preparation).

## Note

For guidance only. It does not replace clinical judgement.

## Author

Juan José González-Henríquez, Research Institute of Biomedical and Health Sciences (IUIBS), Universidad de Las Palmas de Gran Canaria. ORCID [0000-0002-0622-5580](https://orcid.org/0000-0002-0622-5580).

Version 1.0.3, 29 November 2026.
