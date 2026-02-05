There was no option to include a link in the assignment submission. Please see the link below if needed:
https://github.com/AishaWilliams1/correlation-covariance-lab.git

Correlation Coefficient & Covariance Lab (GLAB 330.2.1)

Dataset
Temperature (X) and Ice Cream Sales (Y):
(20, 100), (25, 120), (15, 80)

Step 1: Compute the means
X̄ = (20 + 25 + 15) / 3 = 20
Ȳ = (100 + 120 + 80) / 3 = 100

Step 2: Deviations from the mean
X deviations: 20−20=0, 25−20=5, 15−20=−5
Y deviations: 100−100=0, 120−100=20, 80−100=−20

Step 3: Covariance
Products of deviations:
0·0 = 0
5·20 = 100
−5·−20 = 100

Cov(X,Y) = (0 + 100 + 100) / 3 = 66.67
Interpretation: Positive covariance means X and Y move together (higher temperature → higher sales).

Step 4: Standard deviations
σX = sqrt([(0² + 5² + (−5)²)/3]) = sqrt(50/3) ≈ 4.08
σY = sqrt([(0² + 20² + (−20)²)/3]) = sqrt(800/3) ≈ 16.33

Step 5: Correlation coefficient
ρ = Cov(X,Y) / (σX · σY)
ρ ≈ 66.67 / (4.08 · 16.33) ≈ 1.0

Conclusion
There is a very strong positive linear relationship between temperature and ice cream sales.
