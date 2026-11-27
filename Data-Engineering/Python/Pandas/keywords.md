pd.DataFrame(dict_with_list)      # Fixed capitalization: DataFrame
pd.read_csv("file.csv", chunksize=50000) / df.to_csv('file.csv')
pd.read_excel('file.xlsx') / df.to_excel('file.xlsx')
pd.read_sql()

# Describe
df.head(3)                        # First 3 rows
df.tail(2)                        # Last 2 rows
df.shape                          # (7, 6) -> 7 rows, 6 columns
df.columns                        # Index(['Employee_ID', 'Name', ...])
df.info()                         # Data types + spots missing values (NaN)
df.describe()                     # Mean, min, max for numeric cols
df['Department'].unique()         # array(['IT', 'HR', 'Sales'])
df['Department'].nunique()        # 3
df['City'].value_counts()         # Chennai: 3, Mumbai: 2, Bengaluru: 1, Delhi: 1

# Selection
df.loc[0:2, ['Name', 'Salary']]   # Label-based (inclusive)
df.iloc[0:2, 1:4]                 # Position-based (exclusive)

# Filtering
df[df['Salary'] > 70000]
df.query("Department == 'IT' and Age < 30")

# Range & Membership
df[df['City'].isin(['Chennai', 'Mumbai'])]
df[~df['City'].isin(['Chennai', 'Mumbai'])] # Anti-join / NOT IN
df[df['Age'].between(25, 35)]

# Nulls
df.isna()
df.fillna(0)
df.dropna()

# Duplicates
df.duplicated()
df.drop_duplicates(subset=['user_id'], keep='first')

# Fixes
df['col'].replace({'old_val': 'new_val'})
df['col'].map({'old_val1': 'new_val1', 'old_val2': 'new_val2'})
df['col'].astype(str)
df['col'].round(2)                # NEW: Round decimals

# Custom Logic
df['col'].apply(func)
df['col'].apply(lambda x: x*x)

# Add / Remove / Rename Columns
df = df.assign(Bonus=df['col']*2) # Fixed: .assign() is called on df, not df['new_col']
df.drop(columns=['col1', 'col2'])
df.drop([0, 1, 2])                # Remove these rows
df.rename(columns={'old_col': 'new_col'})

# Sorting & Window Functions
df.sort_index()
sorted_data = df.sort_values(by=['login_time'], ascending=[False])
sorted_data['row_num'] = sorted_data.groupby('user_id').cumcount() + 1              # ROW_NUMBER()
sorted_data['dense_rank'] = sorted_data.groupby('dept')['salary'].rank(method='dense', ascending=False) # NEW: DENSE_RANK()
sorted_data['prev_val'] = sorted_data['revenue'].shift(1)                           # NEW: LAG(1)

# String Methods
df['col'].str.upper()

# GroupBy & Agg & Filter
df.groupby('col1')['col2'].mean() # mean(), max(), min(), sum(), count(), nunique()
df.groupby('col1', as_index=False).agg(                                             # NEW: as_index=False & named agg
    distinct_days=('txn_date', 'nunique'),
    total_spend=('amount', 'sum')
)
df['new_col'] = df.groupby('col1')['col2'].transform('sum')
df.groupby('col1').filter(lambda g: g['col2'].sum() > 600)                          # Fixed: .filter() runs on GroupBy object, not Series

# Joins
pd.merge(df1, df2, on='Employee_ID', how='left')
pd.merge(df1, df2, left_on='Employee_ID', right_on='user_id', how='left')
pd.merge(df1, df2, on='cust_id', how='left_anti')                                   # NEW: Anti-join (Pandas 2.3+)

# Concat
pd.concat([df1, df2], axis=0)     # Union of rows
pd.concat([df1, df2], axis=1)     # Adding more columns
df1.join(df2)                     # Join on index