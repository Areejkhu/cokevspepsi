# cokevspepsi
This notebook is basically me exploring the relationship between Coca-Cola (KO) and Pepsi (PEP) stock returns. I wanted to see whether Pepsi’s daily returns could be explained (or predicted) by Coke’s daily returns.
This notebook is basically me exploring the relationship between Coca-Cola (KO) and Pepsi (PEP) stock returns. I wanted to see whether Pepsi’s daily returns could be explained (or predicted) by Coke’s daily returns.

Here’s what I did step by step:
Pulled in the returns data for both stocks.
Did some basic correlation checks to see if they move together.
Plotted the returns against each other (scatter plot) just to get a visual feel for the relationship.
Ran a linear regression (OLS) with Coke as the independent variable and Pepsi as the dependent variable.
Looked at the regression summary to understand:
The slope (how much Pepsi tends to move when Coke moves).
The intercept (baseline Pepsi return when Coke’s return is zero).
R-squared (how much of Pepsi’s variation can be explained by Coke).
P-values and other stats to check if the relationship is actually meaningful.
What I found: Pepsi and Coke are strongly positively correlated. The model suggests that when Coke’s return goes up by 1%, Pepsi’s tends to move about 0.77% in the same direction. The R-squared was around 0.55, which means Coke explains over half of Pepsi’s movements — pretty solid for two different companies.
Overall, this notebook is just me messing around with financial data, getting comfortable with correlation and regression analysis, and seeing how stats actually play out on real-world stock returns.
