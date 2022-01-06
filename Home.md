Welcome to the Test_Lori wiki!
###  Load your data 
`df=pd.read_csv('tmdb-movies.csv')`

### check for:
#### 1. DUPLICATES<br>
`sum(df.duplicated())`             #check for Duplicates  output --> amount of Duplicates<br>
`df[df.duplicated(keep=False)]`    #show Duplicates <br> 
`df.drop_duplicates(inplace=True)` #drop Duplicates in current df <br>

#### 2. MISSING VALUES

NA / NaN--> <br> 
>**None** is a Python singleton object that is often used for missing data in Python code. NaN : NaN (an acronym for Not a Number)
>To detect NaN values pandas uses either `.isna()` or `.isnull()`.  [isna() vs isnull()](https://datascience.stackexchange.com/questions/37878/difference-between-isna-and-isnull-in-pandas) <br>

`df.isna().values.any()` &emsp; #check for nans >>output _True_ or _False_<br>
`df['column name'].isna().sum()`>  #Count NaN values under a single DataFrame column<br>
`df.isna().sum().sum()`#Count NaN values under an entire DataFrame<br>
`df.loc[[index value]].isna().sum().sum()`#Count NaN values across a single DataFrame row:<br> 
`dfnan = df[df.isna().any(1)]` #show in dfnan zero values if there is any per row(1) or row(axis=1)<br>
or `df[df.isnull().any(1)]`#<br>
Drop Na<br>
`df.dropna(inplace=True)`<br>
`dfnan=df.dropna(subset=['column name1','column name 2'])` # drop selected columns<br>
replace to Na<br>
Python Pandas replace multiple columns zero to Nan [replace multiple columns zero to Nan](https://stackoverflow.com/questions/45416684/python-pandas-replace-multiple-columns-zero-to-nan)<br>
`df['age'] = df['age'].replace(0, np.nan)`#replace 0 with NaN<br><br>
Zeros<br>
drop Zeros<br>
`df = df.drop(df[df.budget_adj == 0].index)` #drop zeros for budget in specific column<br>

#### 3. CLEANING
format<br>
change type<br>
 `df['budget_adj']=df['budget_adj'].astype('int64')`#change to int64 <br>  

devide and round in Column<br>
`df1['budget_adj']=(df1['budget_adj'] / 1000).round(3)`<br>

sort values in a Column<br>
`df1.sort_values(['budget_adj'],ascending=[True])`<br>

find id with lowest value in column<br>
`df['Age'].idxmin()`#output--> rowindex<br>
- check rowindex in : `df.iloc[3,:]` #<br>

check datatype<br>
`type(df['diagnosis'][0])`#further information for an object
