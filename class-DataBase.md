# Overview
The DataBase class is used to store metadata for the database. 

### Instantiation
An instance of DataBase class is instantiated with the path to an MS Access database file.
Example:
```python
solnDB = DataBase(dbPath)
```
_Note: There is an optional debug parameter that can be set during instantiation. Debug controls output and is only intended to be used during development._

### Class Variables
##### TableNames
**TableNames**
A List of table names. 
```python
In : solnDB.TableNames
Out: ['tableName1', 'tableName2','tableName3']
```
QueryNames - List of query names
Relationships - 
Tables - Dictionary of tables. Each instance is of class Table.
Usage: dbName.Tables[tableName]
(TableNames variable contains list of all valid table names)
Queries - Dictionary of queries. Each instance is of class Table.

Methods
None

Note: There are protected variables and methods not listed above. But these are not designed to be used outside of instance instantiation.



