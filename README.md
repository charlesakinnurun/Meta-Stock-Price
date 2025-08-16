### Data Cleaning and Preprocessing
```python
import pandas as pd

# Load the datasets
df = pd.read_csv("datasets/meta.csv.csv")

# Convert the "Date" column to datetime objects
df["Date"] = pd.to_datetime(df["Date"])

# Check for duplicates and missing values
num_duplicates = df.duplicated().sum()
missing_values = df.isnull().sum()

print(f"Number of duplicate rows: {num_duplicates}")
print(missing_values)

# Rename the columns for consistency
df.rename(columns={
    "Date":"date",
    "Open":"open",
    "High":"high",
    "Low":"low",
    "Close":"close",
    "Adj Close":"adj_close",
    "Volume":"volume"
},inplace=True)

# Display the cleaned data information
print(df.info())

# Save the cleaned data
df.to_csv("datasets/meta_cleaned.csv",index=False)
print("Saved Successfully")
```