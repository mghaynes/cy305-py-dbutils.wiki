## Overview
The Table class is used to store metadata for a Table. 

## Instantiation
Tables are instantiated when the database is created. The table class is used to store metadata for both tables and queries. 

## Class Variables
Some of the variables associated with the class depend on if it is instantiated as a table or a query.
* Name
* TableType
* RecordCount
* ColumnCount
* ColumnMetaData
* PrimaryKeys (Table Only)
* ForeignKeys (Table Only)
* SQL (Query Only)

**_Name_** - The name of the table as a text string.
**_TableType_** - The type of the table as a text string. Either 'TABLE' or 'QUERY'
**_RecordCount_** - The number of records in the table/query as an integer.
**_ColumnCount_** - The number of columns in the table/query as an integer.
**_ColumnMetaData_**
**_PrimaryKeys_**
**_ForeignKeys_**
**_SQL_**

### Public Methods


### Private and Protected Methods
