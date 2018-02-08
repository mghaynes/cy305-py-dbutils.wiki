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
**TableNames** - A list of all table names in the database.
```
In : solnDB.TableNames
Out: ['tableName1', 'tableName2','tableName3']
```
**QueryNames** - A list of all query names in the database.

**Relationships** - A dictionary of dictionaries of Relationship tuples. A Relationship tuple includes the tables and fields in the relationship as well as the type of join and referential integrity.
```
In : solnDB.Relationships['tableName']['foreignTableName']['fieldName']
Out: Relationship(Table='tableName', Field='fieldName', RelatedTable='foreignTableName', RelatedField='foreignFieldName', EnforceIntegrity=[True|False], JoinType=['INNER'|'RIGHT'|'LEFT'])
```
**Tables** - A dictionary of tables. Each value in the dictionary is of class Table. 
Usage: dbName.Tables[tableName]
```python
In : solnDB.TableNames
Out: ['tableName1', 'tableName2','tableName3']
```
(TableNames variable contains list of all valid table names)
Queries - Dictionary of queries. Each instance is of class Table.
```python
In : solnDB.TableNames
Out: ['tableName1', 'tableName2','tableName3']
```
Methods
None

Note: There are protected variables and methods not listed above. But these are not designed to be used outside of instance instantiation.



