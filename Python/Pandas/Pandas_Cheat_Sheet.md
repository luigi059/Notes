# Pandas Cheat Sheet

## Import & Setup

```python
import pandas as pd
import numpy as np

pd.set_option("display.max_rows", 100)
pd.set_option("display.max_columns", 50)
pd.set_option("display.float_format", "{:.2f}".format)
pd.set_option("display.max_colwidth", None)
```

## Creating DataFrames & Series

```python
# From dictionary
df = pd.DataFrame({"name": ["Alice", "Bob"], "age": [30, 25]})

# From list of dicts
df = pd.DataFrame([{"a": 1, "b": 2}, {"a": 3, "b": 4}])

# From list of lists
df = pd.DataFrame([[1, 2], [3, 4]], columns=["a", "b"])

# From NumPy array
df = pd.DataFrame(np.random.randn(5, 3), columns=["x", "y", "z"])

# With index
df = pd.DataFrame(data, index=["row1", "row2", "row3"])

# Series
s = pd.Series([10, 20, 30], name="values", index=["a", "b", "c"])
```

## Reading & Writing Data

| Format | Read | Write |
|---|---|---|
| CSV | `pd.read_csv("file.csv")` | `df.to_csv("file.csv", index=False)` |
| Excel | `pd.read_excel("file.xlsx", sheet_name="Sheet1")` | `df.to_excel("file.xlsx", index=False)` |
| JSON | `pd.read_json("file.json")` | `df.to_json("file.json", orient="records")` |
| Parquet | `pd.read_parquet("file.parquet")` | `df.to_parquet("file.parquet")` |
| SQL | `pd.read_sql(query, connection)` | `df.to_sql("table", connection)` |
| Clipboard | `pd.read_clipboard()` | `df.to_clipboard()` |
| HTML | `pd.read_html(url)` | `df.to_html("file.html")` |
| Feather | `pd.read_feather("file.feather")` | `df.to_feather("file.feather")` |
| Pickle | `pd.read_pickle("file.pkl")` | `df.to_pickle("file.pkl")` |

### Common read_csv Parameters
```python
pd.read_csv(
    "file.csv",
    sep=",",                  # delimiter
    header=0,                 # row number for header (None if no header)
    names=["a", "b", "c"],   # custom column names
    index_col="id",           # set index column
    usecols=["a", "b"],       # read only specific columns
    dtype={"a": int},         # specify dtypes
    parse_dates=["date"],     # parse date columns
    na_values=["NA", "?"],    # additional NaN markers
    nrows=1000,               # read only first N rows
    skiprows=5,               # skip first N rows
    encoding="utf-8",         # file encoding
    chunksize=10000,          # read in chunks (returns iterator)
)
```

## Inspecting Data

| Method | Description |
|---|---|
| `df.head(n)` | First n rows (default 5) |
| `df.tail(n)` | Last n rows |
| `df.shape` | (rows, columns) tuple |
| `df.info()` | Dtypes, non-null counts, memory |
| `df.describe()` | Summary statistics |
| `df.describe(include="all")` | Include non-numeric columns |
| `df.dtypes` | Data type of each column |
| `df.columns` | Column names |
| `df.index` | Row index |
| `df.values` | Underlying NumPy array |
| `df.nunique()` | Unique values per column |
| `df["col"].unique()` | Unique values in column |
| `df["col"].value_counts()` | Frequency counts |
| `df.sample(n)` | Random n rows |
| `df.memory_usage(deep=True)` | Memory per column |
| `df.duplicated().sum()` | Count duplicate rows |
| `df.isnull().sum()` | Null counts per column |
| `df.corr()` | Correlation matrix |

## Selecting Data

### Column Selection
```python
df["col"]                       # single column (Series)
df[["col1", "col2"]]            # multiple columns (DataFrame)
df.col                          # attribute access (avoid for assignment)
```

### Row Selection
```python
df[0:5]                         # first 5 rows (slice)
df[df["age"] > 30]              # boolean filter
```

### .loc — Label-Based
```python
df.loc[row_label]                         # single row
df.loc[row_label, "col"]                  # single value
df.loc["r1":"r3"]                         # row range (inclusive)
df.loc["r1":"r3", "col1":"col3"]          # row + column range
df.loc[df["age"] > 30, ["name", "age"]]   # filter + select columns
df.loc[mask, "col"] = value               # conditional assignment
```

### .iloc — Integer Position-Based
```python
df.iloc[0]                      # first row
df.iloc[0, 2]                   # row 0, col 2
df.iloc[0:5]                    # rows 0–4
df.iloc[0:5, 0:3]               # rows 0–4, cols 0–2
df.iloc[[0, 3, 7]]              # specific rows
df.iloc[:, [0, 2]]              # all rows, specific cols
```

### .at / .iat — Fast Scalar Access
```python
df.at[label, "col"]             # single value by label
df.iat[0, 2]                    # single value by position
```

### Boolean Indexing
```python
df[df["age"] > 30]                            # simple condition
df[(df["age"] > 30) & (df["city"] == "NYC")]  # AND (use &)
df[(df["age"] < 20) | (df["age"] > 60)]       # OR (use |)
df[~(df["status"] == "inactive")]              # NOT (use ~)
df[df["name"].isin(["Alice", "Bob"])]          # isin
df[df["score"].between(50, 100)]               # between
df[df["col"].str.contains("pattern")]          # string filter
df.query("age > 30 and city == 'NYC'")         # query syntax
```

## Adding & Modifying Columns

```python
# New column
df["new_col"] = df["a"] + df["b"]

# Conditional column
df["grade"] = np.where(df["score"] >= 90, "A", "B")

# Multiple conditions
conditions = [
    df["score"] >= 90,
    df["score"] >= 80,
    df["score"] >= 70,
]
choices = ["A", "B", "C"]
df["grade"] = np.select(conditions, choices, default="F")

# Apply function
df["upper"] = df["name"].apply(str.upper)
df["result"] = df.apply(lambda row: row["a"] * row["b"], axis=1)

# Assign (returns new df, chainable)
df = df.assign(
    bmi=lambda x: x["weight"] / (x["height"] / 100) ** 2,
    category=lambda x: x["bmi"].apply(classify),
)

# Map values
df["abbrev"] = df["state"].map({"California": "CA", "Texas": "TX"})

# Rename columns
df = df.rename(columns={"old_name": "new_name"})
df.columns = ["a", "b", "c"]                   # rename all
df.columns = df.columns.str.lower().str.replace(" ", "_")  # clean names

# Change dtype
df["col"] = df["col"].astype(int)
df["date"] = pd.to_datetime(df["date"])
df["cat"] = df["cat"].astype("category")

# Insert column at position
df.insert(1, "new_col", values)

# Drop columns
df = df.drop(columns=["col1", "col2"])
```

## Handling Missing Data

| Method | Description |
|---|---|
| `df.isnull()` | Boolean mask of NaN values |
| `df.notnull()` | Opposite of isnull |
| `df.isnull().sum()` | Count NaNs per column |
| `df.isnull().sum().sum()` | Total NaN count |
| `df.dropna()` | Drop rows with any NaN |
| `df.dropna(how="all")` | Drop rows where all values NaN |
| `df.dropna(subset=["col"])` | Drop rows where col is NaN |
| `df.dropna(thresh=3)` | Keep rows with at least 3 non-NaN |
| `df.fillna(0)` | Fill NaN with value |
| `df.fillna(method="ffill")` | Forward fill |
| `df.fillna(method="bfill")` | Backward fill |
| `df["col"].fillna(df["col"].mean())` | Fill with mean |
| `df.interpolate()` | Linear interpolation |
| `df.replace({"?": np.nan})` | Replace values with NaN |

## Sorting

```python
df.sort_values("col")                              # ascending
df.sort_values("col", ascending=False)             # descending
df.sort_values(["col1", "col2"], ascending=[True, False])  # multi-col
df.sort_index()                                    # sort by index
df.nsmallest(5, "col")                             # 5 smallest
df.nlargest(5, "col")                              # 5 largest
df["col"].rank(method="dense")                     # rank values
```

## Grouping & Aggregation

### GroupBy
```python
g = df.groupby("category")
g = df.groupby(["cat1", "cat2"])

# Single aggregation
g["value"].sum()
g["value"].mean()
g.size()                         # group sizes

# Multiple aggregations
g["value"].agg(["mean", "sum", "count", "std"])

# Different aggs per column
g.agg(
    total_sales=("sales", "sum"),
    avg_price=("price", "mean"),
    count=("id", "count"),
)

# Named aggregation (recommended)
g.agg(
    total=pd.NamedAgg(column="sales", aggfunc="sum"),
    average=pd.NamedAgg(column="price", aggfunc=np.mean),
)

# Custom function
g["value"].agg(lambda x: x.max() - x.min())

# Transform (returns same-sized output)
df["zscore"] = g["value"].transform(lambda x: (x - x.mean()) / x.std())
df["pct_of_group"] = g["sales"].transform(lambda x: x / x.sum())

# Filter groups
g.filter(lambda x: x["value"].mean() > 50)

# Apply
g.apply(lambda x: x.nlargest(3, "score"))
```

### Aggregation Functions
`sum`, `mean`, `median`, `min`, `max`, `count`, `std`, `var`, `first`, `last`, `nunique`, `sem`, `prod`, `cumsum`, `cummax`, `cummin`, `cumprod`

## Pivot Tables & Reshaping

### Pivot Table
```python
pd.pivot_table(
    df,
    values="sales",
    index="region",
    columns="quarter",
    aggfunc="sum",
    fill_value=0,
    margins=True,              # row/column totals
)
```

### Pivot (no aggregation)
```python
df.pivot(index="date", columns="product", values="sales")
```

### Melt (wide → long)
```python
pd.melt(
    df,
    id_vars=["name"],
    value_vars=["math", "science"],
    var_name="subject",
    value_name="score",
)
```

### Stack / Unstack
```python
df.stack()                     # columns → rows (MultiIndex)
df.unstack()                   # rows → columns
df.unstack(level=0)            # specific level
```

### Crosstab
```python
pd.crosstab(df["gender"], df["department"], margins=True)
pd.crosstab(df["a"], df["b"], values=df["c"], aggfunc="mean")
```

### Explode (list column → rows)
```python
df.explode("tags")
```

## Merging & Joining

### Merge (SQL-style join)
```python
pd.merge(left, right, on="key")                        # inner join
pd.merge(left, right, on="key", how="left")            # left join
pd.merge(left, right, on="key", how="right")           # right join
pd.merge(left, right, on="key", how="outer")           # full outer
pd.merge(left, right, left_on="id", right_on="emp_id") # different names
pd.merge(left, right, on=["key1", "key2"])              # multiple keys
pd.merge(left, right, on="key", suffixes=("_l", "_r")) # handle duplicates
pd.merge(left, right, left_index=True, right_on="key") # index + column
```

### Concat (stack DataFrames)
```python
pd.concat([df1, df2])                          # stack rows
pd.concat([df1, df2], ignore_index=True)       # reset index
pd.concat([df1, df2], axis=1)                  # stack columns side by side
pd.concat([df1, df2], keys=["src1", "src2"])   # add source label
```

### Join (index-based)
```python
df1.join(df2, how="left")                      # join on index
df1.join(df2, on="key")                        # df1 column to df2 index
```

### Combine / Compare
```python
df1.combine_first(df2)         # fill NaN in df1 with df2
df1.compare(df2)               # show differences (same shape required)
```

## String Operations (`.str` accessor)

```python
df["name"].str.lower()
df["name"].str.upper()
df["name"].str.title()
df["name"].str.strip()
df["name"].str.len()
df["name"].str.contains("pattern", regex=True, na=False)
df["name"].str.startswith("A")
df["name"].str.endswith("z")
df["name"].str.replace("old", "new", regex=False)
df["name"].str.extract(r"(\d+)")           # regex capture group
df["name"].str.findall(r"\d+")
df["name"].str.split(",", expand=True)     # split into columns
df["name"].str.cat(sep=", ")               # concatenate all
df["name"].str.pad(10, side="left", fillchar="0")
df["name"].str.slice(0, 5)
df["name"].str.get(0)                      # first character
df["name"].str.count("a")
df["col"].str.zfill(5)                     # zero-pad
```

## DateTime Operations (`.dt` accessor)

```python
df["date"] = pd.to_datetime(df["date"])
df["date"] = pd.to_datetime(df["date"], format="%Y-%m-%d")

# Extract components
df["date"].dt.year
df["date"].dt.month
df["date"].dt.day
df["date"].dt.hour
df["date"].dt.minute
df["date"].dt.dayofweek           # 0=Monday
df["date"].dt.day_name()
df["date"].dt.month_name()
df["date"].dt.quarter
df["date"].dt.week                # week of year
df["date"].dt.date                # date only (no time)
df["date"].dt.time                # time only

# Arithmetic
df["date"] + pd.Timedelta(days=7)
df["duration"] = df["end"] - df["start"]
df["duration"].dt.total_seconds()

# Floor / Ceil
df["date"].dt.floor("H")          # floor to hour
df["date"].dt.ceil("D")           # ceil to day

# Date ranges
pd.date_range("2024-01-01", periods=12, freq="MS")   # month starts
pd.date_range("2024-01-01", "2024-12-31", freq="B")  # business days

# Resample (time-series groupby)
df.set_index("date").resample("M").sum()      # monthly sum
df.set_index("date").resample("W").mean()     # weekly mean
df.set_index("date").resample("Q").agg({"sales": "sum", "price": "mean"})

# Rolling window
df["rolling_avg"] = df["value"].rolling(window=7).mean()
df["expanding_sum"] = df["value"].expanding().sum()
df["ewm"] = df["value"].ewm(span=7).mean()   # exponential weighted
```

### Common Frequencies
`D` (day), `B` (business day), `W` (week), `MS` (month start), `ME` (month end), `QS` (quarter start), `QE` (quarter end), `YS` (year start), `YE` (year end), `H` (hour), `min` (minute), `s` (second)

## Window Functions

```python
df["cumsum"] = df["val"].cumsum()
df["cummax"] = df["val"].cummax()
df["pct_change"] = df["val"].pct_change()
df["diff"] = df["val"].diff()
df["shift_1"] = df["val"].shift(1)             # lag
df["shift_neg1"] = df["val"].shift(-1)         # lead
df["rank"] = df["val"].rank(ascending=False)
df["rolling_7d"] = df["val"].rolling(7).mean()
df["expanding_mean"] = df["val"].expanding().mean()
```

## MultiIndex

```python
# Create
df = df.set_index(["region", "city"])

# Access
df.loc[("West", "LA")]
df.loc["West"]                    # all cities in West
df.xs("LA", level="city")        # cross-section

# Reset
df = df.reset_index()

# Swap levels
df = df.swaplevel()

# Sort
df = df.sort_index()

# Names
df.index.names
df.index.get_level_values("region")
```

## Categorical Data

```python
df["grade"] = df["grade"].astype("category")
df["grade"] = pd.Categorical(df["grade"], categories=["F","D","C","B","A"], ordered=True)

df["grade"].cat.codes               # numeric codes
df["grade"].cat.categories          # category list
df["grade"].cat.add_categories(["A+"])
df["grade"].cat.remove_unused_categories()
df["grade"].cat.rename_categories({"A": "Excellent"})

# Benefits: less memory, enables sorting by custom order
df.sort_values("grade")             # sorts by category order
```

## Useful Patterns & Recipes

### Chaining Operations
```python
result = (
    df
    .query("age > 18")
    .assign(bmi=lambda x: x["weight"] / (x["height"]/100)**2)
    .groupby("gender")
    .agg(avg_bmi=("bmi", "mean"))
    .sort_values("avg_bmi", ascending=False)
    .reset_index()
)
```

### Pipe for Custom Functions
```python
def remove_outliers(df, col, n_std=3):
    mean, std = df[col].mean(), df[col].std()
    return df[df[col].between(mean - n_std*std, mean + n_std*std)]

result = df.pipe(remove_outliers, "value")
```

### Memory Optimization
```python
# Downcast numerics
df["int_col"] = pd.to_numeric(df["int_col"], downcast="integer")
df["float_col"] = pd.to_numeric(df["float_col"], downcast="float")

# Use categories for low-cardinality strings
df["status"] = df["status"].astype("category")

# Read chunks for large files
chunks = pd.read_csv("big.csv", chunksize=100_000)
result = pd.concat(chunk.query("col > 0") for chunk in chunks)
```

### Binning / Discretizing
```python
df["age_group"] = pd.cut(df["age"], bins=[0, 18, 35, 50, 65, 100],
                          labels=["<18", "18-35", "36-50", "51-65", "65+"])
df["quartile"] = pd.qcut(df["score"], q=4, labels=["Q1","Q2","Q3","Q4"])
```

### Duplicate Handling
```python
df.duplicated()                              # boolean mask
df.duplicated(subset=["col1", "col2"])       # check specific cols
df.drop_duplicates()
df.drop_duplicates(subset=["col"], keep="last")
```

### Apply with Progress (tqdm)
```python
from tqdm import tqdm
tqdm.pandas()
df["result"] = df["col"].progress_apply(expensive_func)
```

### Style / Display
```python
df.style.highlight_max(axis=0)
df.style.background_gradient(cmap="Blues")
df.style.format({"price": "${:.2f}", "pct": "{:.1%}"})
```

## Quick Plotting

```python
df["col"].plot.hist(bins=30)
df.plot.scatter(x="a", y="b")
df.plot.bar(x="name", y="value")
df.plot.box()
df.plot.line(x="date", y="value")
df.plot.area()
df.plot.pie(y="share")
df.groupby("cat")["val"].mean().plot.barh()
df.plot(subplots=True, figsize=(12, 8))
```

## Performance Tips

| Tip | Details |
|---|---|
| Avoid iterrows | Use vectorized ops, `apply`, or `itertuples` instead |
| Use vectorized string ops | `df["col"].str.method()` over `apply` |
| Use `query()` for filtering | Often faster and more readable |
| Use categories | Saves memory for repeated strings |
| Use appropriate dtypes | `int8/16/32` vs `int64`, `float32` vs `float64` |
| Use `eval()` for complex expressions | `df.eval("c = a + b")` |
| Read only needed columns | `usecols=` in `read_csv` |
| Use Parquet over CSV | Faster read/write, smaller size, preserves dtypes |
| Avoid `append` in loops | Collect in list, then `pd.concat` once |

---

*Applies to pandas 1.5+ / 2.x. Some methods may vary between versions.*
