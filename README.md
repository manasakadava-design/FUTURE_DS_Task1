# Task 1: Exploratory Data Analysis - Titanic Dataset

## Objective
Titanic dataset meeda EDA cheyadam. Missing values handle chesi, categorical data encode chesi, correlation heatmap visualize cheyyadam.

## Steps Done
1. **Data Loading**: Pandas tho train.csv load chesi df.info() & df.describe() chesam
2. **Missing Values**: Age column lo missing values ni mean tho fill chesam. Embarked ni mode tho fill chesam. Cabin column drop chesam due to 77% missing
3. **Encoding**: Sex & Embarked columns ni pd.get_dummies() tho numerical ga marcham
4. **Visualization**: Seaborn heatmap tho correlation matrix create chesam

## Key Insights from Heatmap
- `Sex_male` vs `Survived` correlation = -0.54 → Females survival rate ekkuva
- `Pclass` vs `Survived` correlation = -0.34 → Higher class = higher survival
- `Age` ki `Survived` tho weak correlation undi

## Tools & Libraries Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

## Output File
`Task1.ipynb` - Complete notebook with code & output
`output/heatmap.png` - Correlation heatmap image
