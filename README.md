📊 Task 5 — Exploratory Data Analysis & Visualization (Python)

📌 Objective

The objective of this task is to perform Exploratory Data Analysis (EDA) using Python to uncover meaningful insights from the dataset through statistical analysis and visualizations.
This task focuses on understanding relationships between variables and presenting insights clearly for business or analytical decision-making.

🛠 Tools & Technologies Used

Python 3

Jupyter Notebook

Pandas – data manipulation

NumPy – numerical operations

Matplotlib – basic visualizations

Seaborn – advanced statistical visualizations

📂 Dataset Description

The dataset contains both numerical and categorical variables

Key columns used for analysis include:

Survived

Pclass

Fare

Age

Other passenger-related attributes

Non-numeric columns were excluded from correlation analysis to avoid errors.

🔍 Steps Performed
1️⃣ Data Loading & Inspection

Loaded dataset using pandas.read_csv()

Checked:

Dataset shape

Column names

Missing values

Data types

2️⃣ Data Cleaning

Handled missing values where required

Filtered numeric columns only for correlation analysis

Ensured compatibility with visualization libraries

3️⃣ Exploratory Data Analysis

Statistical summary using describe()

Identified important numerical features affecting survival

Examined relationships between variables

4️⃣ Correlation Heatmap Visualization

Generated a correlation heatmap using Seaborn

Visualized strength and direction of relationships between numeric variables

Added interpretation text directly below the chart for clarity

plt.figure(figsize=(10,6))
sns.heatmap(df.corr(numeric_only=True), annot=True, cmap='coolwarm')
plt.title("Correlation Heatmap")
plt.figtext(
    0.5, -0.15,
    "The heatmap shows strong correlation between Fare and Pclass.\n"
    "Survival is moderately correlated with Fare and Pclass, indicating passengers in higher classes had better survival chances.",
    wrap=True,
    horizontalalignment='center',
    fontsize=10
)
plt.show()

📈 Key Insights

Fare and Pclass show a strong correlation

Survival is moderately correlated with:

Fare

Passenger class

Passengers in higher classes had better survival chances

These insights indicate socio-economic factors played a significant role in survival outcomes.

✅ Outcome

Successfully completed EDA using Python

Identified meaningful relationships using correlation analysis

Created professional, presentation-ready visualizations

Delivered insights that support data-driven decision making

🎯 Learning Outcomes

Gained hands-on experience with Python EDA

Learned to handle mixed data types

Understood how to interpret correlation matrices

Improved ability to present insights clearly

📌 Conclusion

This task demonstrates the effective use of Python for data analysis and visualization.
The insights derived from the dataset highlight the importance of feature relationships and reinforce the value of exploratory analysis before building predictive models
