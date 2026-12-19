# Retail sales: exploratory data analysis

**Where does a retailer make money, and where does it lose it?** An exploratory analysis of 10,194 sales in Python, prepared as the first step toward a sales prediction model.

*Resumen en español: análisis exploratorio de 10,194 ventas retail para entender qué categorías, regiones y descuentos dejan ganancia. El cuaderno está en español.*

![Average profit by discount level: positive up to 20%, negative from 30%](images/discounts.png)

## Main findings

- **Discounts of 30% or more lose money on average.** Average profit is positive at every level up to 20% and negative at every level from 30%.
- **Furniture sells well but earns little.** It brings in $754,748 in sales with a 2.6% margin, compared with 17.4% for Technology and 17.2% for Office Supplies.
- **West leads in sales** ($739,814), followed by East ($691,828), Central ($503,171) and South ($391,722).
- **A few large orders pull the average up.** The average sale is $228 and the median is $54.

These are patterns in the data, not proof of cause.

| Category | Sales | Profit | Margin |
|---|---:|---:|---:|
| Technology | $839,893 | $146,543 | 17.4% |
| Office Supplies | $731,893 | $126,023 | 17.2% |
| Furniture | $754,748 | $19,730 | 2.6% |

## Open the analysis

**[Notebook with code, charts and results](Exploratory%20Data%20Analysis%20for%20Sales%20Prediction.ipynb)** (in Spanish)

It covers data quality, distributions, correlations, categories, regions, discounts, shipping and customer segments.

## Run it

1. Download the [Superstore dataset from Kaggle](https://www.kaggle.com/datasets/himanshuuike/superstore-sales-dataset) and save it next to the notebook as `samplesuperstore.csv`.
2. Install the libraries: `pip install pandas numpy matplotlib seaborn jupyter`
3. Open the notebook with `jupyter notebook`.

## Team

Course project for Introduction to Machine Learning.

- **Bryan Abreu:** project lead and exploratory analysis
- **Carlos Luciano:** documentation and analysis support
