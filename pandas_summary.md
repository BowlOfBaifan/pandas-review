# Pandas Functions Overview

[cite_start]This document summarizes the pandas functions used in the provided material for data reading, cleaning, and analysis[cite: 1, 3].

---

## Data Loading and Output

- **`pd.read_csv('filename.csv')`**
  [cite_start]Reads a CSV file into a DataFrame[cite: 50, 630].
  [cite_start]Example: `data = pd.read_csv('resale-flat-prices.csv')` [cite: 176]
- **`pd.read_excel('filename.xlsx')`**
  [cite_start]Reads an Excel file into a DataFrame[cite: 51, 170].
  [cite_start]Example: `df = pd.read_excel('data.xlsx')` [cite: 51]
- **`pd.read_json('filename.json')`**
  [cite_start]Reads JSON data into a DataFrame[cite: 52, 172].
  [cite_start]Example: `df = pd.read_json('data.json')` [cite: 52]
- **`pd.read_html('filename.html')`**
  [cite_start]Reads HTML tables into a list of DataFrames[cite: 52, 171].
  [cite_start]Example: `df = pd.read_html('data.html')` [cite: 52]
- **`pd.read_sql('tableName')`**
  [cite_start]Reads data from a SQL database table[cite: 53].
  [cite_start]Example: `df = pd.read_sql('users')` [cite: 53]
- **`df.to_csv('filename')`**
  [cite_start]Writes the DataFrame content to a CSV file[cite: 56].
  [cite_start]Example: `df.to_csv('output.csv')` [cite: 56]

---

## Data Inspection and Selection

- **`pd.Series(data, index)`**
  [cite_start]Creates a one-dimensional labeled array[cite: 22, 32].
  [cite_start]Example: `mySeries = pd.Series([1.6, 1.8], index=['Bob', 'Nicole'])` [cite: 32]
- **`pd.DataFrame(data)`**
  [cite_start]Creates a two-dimensional tabular data structure[cite: 40, 75].
  [cite_start]Example: `myDf = pd.DataFrame({'Name': ['Bob'], 'Height': [1.6]})` [cite: 75, 82]
- **`df.head()`**
  [cite_start]Displays the first 5 rows of the DataFrame[cite: 67, 182].
  [cite_start]Example: `print(data.head())` [cite: 636]
- **`df.tail()`**
  [cite_start]Displays the last 5 rows of the DataFrame[cite: new].
  [cite_start]Example: `print(data.tail())`
- **`df.shape`**
  [cite_start]Returns a tuple representing the dimensionality of the DataFrame (rows, columns)[cite: new].
  [cite_start]Example: `print(data.shape)`
- **`df.info()`**
  [cite_start]Prints a concise summary of the DataFrame including index dtype and column dtypes, non-null values and memory usage[cite: new].
  [cite_start]Example: `data.info()`
- **`df.columns.tolist()`**
  [cite_start]Returns the names of the DataFrame columns as a list[cite: 180].
  [cite_start]Example: `cols = data.columns.tolist()` [cite: 631]
- **`df.describe()`**
  [cite_start]Generates descriptive statistics for numerical columns[cite: 274].
  [cite_start]Example: `print(data.describe())` [cite: 642]
- **`df['col'].unique()`**
  [cite_start]Returns an array of unique values in a column[cite: 331, 1191].
  [cite_start]Example: `num_years = len(data2['year'].unique())` [cite: 331]
- **`df['col'].nunique()`**
  [cite_start]Counts the number of unique entries in specified columns[cite: 1065].
  [cite_start]Example: `print(data2[nonObjVars].nunique())` [cite: 1065]
- **`df['col'].value_counts()`**
  [cite_start]Returns the frequency counts of unique values[cite: 188, 937].
  [cite_start]Example: `counts = data2['town'].value_counts()` [cite: 937]

---

## Data Cleaning and Transformation

- **`df.drop(labels, axis, inplace)`**
  [cite_start]Removes specified rows or columns[cite: 279, 769].
  [cite_start]Example: `data2.drop(['month'], axis=1, inplace=True)` [cite: 769]
- **`df.dropna()`**
  [cite_start]Removes all rows that contain missing values[cite: 298, 1678].
  [cite_start]Example: `data3 = data2.dropna()` [cite: 298]
- **`df['col'].fillna(value)`**
  [cite_start]Fills missing (NaN) values with a specific value[cite: 1854].
  [cite_start]Example: `df['nrooms'].fillna(3.0)` [cite: 1854, 1855]
- **`df.isnull()`**
  [cite_start]Identifies missing values across the DataFrame[cite: 285, 1461].
  [cite_start]Example: `missing_count = data2.isnull().sum()` [cite: 1461]
- **`df['col'].map(dict)`**
  [cite_start]Maps values of a Series using a dictionary or function[cite: 336, 1432].
  [cite_start]Example: `data2['flat_type'] = data2['flat_type'].map(flat_type_dict)` [cite: 1432]
- **`df['col'].astype(type)`**
  [cite_start]Converts the data type of a column[cite: 1271, 1322].
  [cite_start]Example: `data2['nrooms'] = data2['nrooms'].astype('float')` [cite: 1322]
- **`pd.to_datetime(column)`**
  [cite_start]Converts a column of strings into datetime objects[cite: 310, 719].
  [cite_start]Example: `data2['year_month'] = pd.to_datetime(data2['month'])` [cite: 719]
- **`df.apply(function)`**
  [cite_start]Applies a function along an axis of the DataFrame[cite: new].
  [cite_start]Example: `data2['year'] = data2['month'].apply(lambda x: x.split('-')[0])`
- **`df.sort_values(by=col)`**
  [cite_start]Sorts by the values along either axis[cite: new].
  [cite_start]Example: `data2.sort_values(by='resale_price', ascending=False)`
- **`pd.concat([df1, df2])`**
  [cite_start]Concatenates pandas objects along a particular axis[cite: new].
  [cite_start]Example: `combined_df = pd.concat([df1, df2])`
- **`df.merge(right, on=col)`**
  [cite_start]Merge DataFrame or named Series objects with a database-style join[cite: new].
  [cite_start]Example: `merged_df = pd.merge(df1, df2, on='key')`

---

## Data Analysis

- **`df.groupby([cols])[target].mean()`**
  [cite_start]Groups data to perform aggregate calculations[cite: 232, 264].
  [cite_start]Example: `data2.groupby(['small_flat'])['resale_price'].mean()` [cite: 1246]
- **`df['col'].str.extract('regex')`**
  [cite_start]Extracts specific patterns from a string column[cite: 1281, 1356].
  [cite_start]Example: `data2['nrooms'] = data2['flat_type'].str.extract('(\d+)')` [cite: 1281]
- **`df.unstack()`**
  [cite_start]Pivots a level of index labels for better visualization[cite: 232, 776].
  [cite_start]Example: `fig = data2.groupby(['year', 'month'])['price'].sum().unstack().plot()` [cite: 776]
- **`df.pivot_table(values, index, columns, aggfunc)`**
  [cite_start]Create a spreadsheet-style pivot table as a DataFrame[cite: new].
  [cite_start]Example: `table = pd.pivot_table(data, values='D', index=['A', 'B'], columns=['C'], aggfunc=np.sum)`
