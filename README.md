# Cafe Sales Analysis (2023)

## Questions
1. Which products do customers buy the most?
2. Which products bring in the most money?
3. How does revenue change over time?

## Data cleaning
- Replaced ERROR and UNKNOWN values in Item with missing values.
- Filled missing Quantity, Price Per Unit and Total Spent where they could be calculated.

## Findings
1. Coffee sold the most units (3,534), narrowly ahead of Juice (3,505).
2. Salad earned the most (17,320), followed by Sandwich (13,664) and Smoothie (13,320).
3. Monthly revenue was fairly steady (6,633.5 to 7,350). February's dip is largely explained by its fewer days.

## Conclusion
The most popular item is not the biggest earner. Coffee sells the most units but ranks sixth in revenue, while Salad leads in money earned. The cafe could keep Salad well stocked and test pairing it with Coffee.

## Limitations
Rows with an unknown item are left out of the product results, and rows with no valid date are left out of the monthly results.

## Tools
Python, pandas, matplotlib
