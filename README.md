# iris-analysis
import pandas as pd

# ----------------------------
# 1. Load the datasets
# ----------------------------

sepal_df = pd.read_csv("Sepal_Data.csv")
petal_df = pd.read_csv("Petal_Data.csv")

# ----------------------------
# 2. Combine the datasets
# ----------------------------
# Assumes both files share:
# sample_id and species columns

combined_df = pd.merge(
    sepal_df,
    petal_df,
    on=["sample_id", "species"]
)

# Reorder columns for clarity
combined_df = combined_df[
    [
        "sample_id",
        "species",
        "petal_length",
        "petal_width",
        "sepal_length",
        "sepal_width"
    ]
]

print("Combined DataFrame:")
print(combined_df.head())


# ----------------------------
# 3. Correlation Calculations
# ----------------------------

numeric_columns = [
    "petal_length",
    "petal_width",
    "sepal_length",
    "sepal_width"
]

correlation_matrix = combined_df[numeric_columns].corr()

print("\nCorrelation Matrix:")
print(correlation_matrix)

# Extract the 6 unique pairwise comparisons
print("\n6 Pairwise Correlations:")
pairs = [
    ("petal_length", "petal_width"),
    ("petal_length", "sepal_length"),
    ("petal_length", "sepal_width"),
    ("petal_width", "sepal_length"),
    ("petal_width", "sepal_width"),
    ("sepal_length", "sepal_width")
]

for col1, col2 in pairs:
    corr_value = correlation_matrix.loc[col1, col2]
    print(f"{col1} vs {col2}: {corr_value:.4f}")


# ----------------------------
# 4. Mean (Average)
# ----------------------------

mean_values = combined_df[numeric_columns].mean()

print("\nAverage (Mean) of Each Variable:")
print(mean_values)


# ----------------------------
# 5. Median
# ----------------------------

median_values = combined_df[numeric_columns].median()

print("\nMedian of Each Variable:")
print(median_values)


# ----------------------------
# 6. Standard Deviation
# ----------------------------

std_values = combined_df[numeric_columns].std()

print("\nStandard Deviation of Each Variable:")
print(std_values)
Based on the statistical measurements from Part 1, Versicolor and Virginica are the most similar species, while Setosa is the least similar compared to the other two. When looking at the averages, Versicolor and Virginica have relatively close mean values for petal length and petal width, and their sepal measurements also show noticeable overlap. In addition, the strong positive correlation between petal length and petal width supports how closely related their growth patterns are. Their standard deviations indicate some variation, but the ranges still overlap enough to suggest similarity. On the other hand, Setosa stands out clearly in the dataset. Its mean petal length and petal width are significantly smaller than those of Versicolor and Virginica, and there is minimal overlap in those measurements. The differences in petal dimensions, along with the overall separation shown in the correlation results, make Setosa the least similar species in the dataset. The main purpose of this project was to take two separate datasets, one with sepal measurements and one with petal measurements, combine them into one clean dataset, and then use statistics to understand patterns in the data. Instead of just calculating numbers, the goal was to see what those numbers actually tell us about the similarities and differences between iris species. By calculating correlations, means, medians, and standard deviations, I was able to explore how the different flower measurements relate to each other and how they help distinguish one species from another. Overall, this project was about practicing real data workflow steps, loading data, cleaning it, organizing it, analyzing it, and interpreting the results.

To keep the code organized and easier to manage, I used an object-oriented approach by creating a class called IrisAnalysis. I didn’t want everything written in one long script because that can get messy fast. Using a class helped group related tasks together and made the program feel more structured and professional. The class includes attributes like sepal_df and petal_df to store the original datasets, combined_df to hold the merged data, and numeric_columns to keep track of which variables should be used for statistical calculations. Keeping the numeric columns in a list made it easier to apply calculations without repeating code over and over.

Each method in the class has a clear purpose. The load_data() method reads in the CSV files. The merge_data() method combines them using sample_id and species so everything lines up correctly. The statistical methods like calculate_correlations(), calculate_mean(), calculate_median(), and calculate_std() handle the actual analysis. Breaking these steps into separate methods made the logic easier to follow and made debugging simpler if something went wrong. It also makes the program easier to expand later.

There are a few limitations in this project. It assumes the two datasets match perfectly and doesn’t include extra checks for missing or incorrect data. It also analyzes the dataset as a whole instead of grouping by species for deeper comparison, and it doesn’t include visualizations to show the patterns visually. Even with those limitations, the structure of the code makes it easy to improve in the future. Overall, this project helped me think more about writing organized code, not just code that works, and about interpreting statistics instead of just calculating them.
