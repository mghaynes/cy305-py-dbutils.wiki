## Overview
The DataBase class is used to store metadata for the database. 

## Instantiation
An instance of DataBase class is instantiated with the path to an MS Access database file.
Example:
```python
solnDB = DataBase(dbPath)
```
_Note: There is an optional debug parameter that can be set during instantiation. Debug controls output and is only intended to be used during development._

## Class Variables
<a href="#TableNames">TableNames</a> | <a href="#QueryNames">QueryNames</a> | <a href="#Tables">Tables</a> | <a href="#Queries">Queries</a> | <a href="#Relationships">Relationships</a>

<a id=#TableNames>**_TableNames_**</a> - A list of all table names in the database.
```
In : solnDB.TableNames
Out: ['tableName1', 'tableName2','tableName3']
```
**_QueryNames_** - A list of all query names in the database.

**_Tables_** - A dictionary of tables. Each value in the dictionary is of class Table. See [class Table documentation](https://github.com/mghaynes/cy305-py-dbutils/wiki/class-Table) for documentation on Table variables and methods.
```
In : solnDB.Tables['tableName']
Out: <Table>
```
The TableNames variable is a list of all the table names (i.e. keys) in the Tables dictionary.

**_Queries_** - Dictionary of queries. Each value in the dictionary is of class Table. See [class Table documentation](https://github.com/mghaynes/cy305-py-dbutils/wiki/class-Table) for documentation on Table variables and methods. The QueryNames variable is a list of all the query names (i.e. keys) in the Queries dictionary.

<div id="Relationships"></div> **_Relationships_** - A dictionary of dictionaries of Relationship tuples. A Relationship tuple includes the tables and fields in the relationship as well as the type of join and referential integrity.
```
In : solnDB.Relationships['tableName']['foreignTableName']['fieldName']
Out: Relationship(Table='tableName', Field='fieldName', RelatedTable='foreignTableName', RelatedField='foreignFieldName', EnforceIntegrity=[True|False], JoinType=['INNER'|'RIGHT'|'LEFT'])
```
### Public Methods
None

### Private and Protected Methods
There are private and protected variables and methods. Use of these variable and methods is beyond the scope of this documentation. The private and protected methods are not designed to be used by end users.