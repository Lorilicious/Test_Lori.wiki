Welcome to the Test_Lori wiki!
###  Load your data 
df=pd.read_csv('tmdb-movies.csv')

### check for:
#### 1. DUBLICATES
`sum(df.duplicated())`             #check for Duplicates  
`df[df.duplicated(keep=False)]`    #show Duplicates  
`df.drop_duplicates(inplace=True)` #drop Duplicates in current df 

#### 2. MISSING VALUES

NA / NaN--> <br> 
>**None** is a Python singleton object that is often used for missing data in Python code. NaN : NaN (an acronym for Not a Number)
>To detect NaN values pandas uses either `.isna()` or `.isnull()`.  [isna() vs isnull()](https://datascience.stackexchange.com/questions/37878/difference-between-isna-and-isnull-in-pandas) <br>

`df.isna().values.any()` &emsp; #check for nans >>output _True_ or _False_<br>
`df['column name'].isna().sum()`>  #Count NaN values under a single DataFrame column<br>
`df.isna().sum().sum()`#Count NaN values under an entire DataFrame<br>
`df.loc[[index value]].isna().sum().sum()`#Count NaN values across a single DataFrame row:<br> 
`dfnan = df[df.isna().any(1)]` #show in dfnan zero values if there is any per row(1) or row(axis=1)<br>
Drop Na<br>
`df.dropna(inplace=True)`<br>
`dfnan=df.dropna(subset=['column name1','column name 2'])` # drop selected columns<br>
    