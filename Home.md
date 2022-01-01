Welcome to the Test_Lori wiki!
###  Load your data 
df=pd.read_csv('tmdb-movies.csv')

### check for:
#### 1. DUBLICATES
`sum(df.duplicated())`            #check for Duplicates  
`df[df.duplicated(keep=False)]`    #show Duplicates  
`df.drop_duplicates(inplace=True)` #drop Duplicates in current df 

#### 2. MISSING VALUES

NA--> 
>To detect NaN values pandas uses either `.isna()` or `.isnull()`. Na and Zero are same for date frame: [isna() vs isnull()] 
 
(https://datascience.stackexchange.com/questions/37878/difference-between-isna-and-isnull-in-pandas) <br>
    `df.isna().values.any()` #check for nans >>output _True_ or _False_<br>
    `dfnan = df[df.isna().any(1)]` #show in dfnan zero values if there is any per row(1) or row(axis=1)<br>
    `df.dropna(inplace=True)`<br>
  Zero<br>
    `df.isnull().values.any()`  #check if Zero values exsist
    `df[df.isnull().any(1)]`    #show zero valuesif there is any per row(1)