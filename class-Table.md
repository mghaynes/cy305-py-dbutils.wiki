## Overview
The Table class is used to store metadata for a table or query. 

## Instantiation
Tables are instantiated when the database is created. 

## Class Variables
* Name
* TableType
* RecordCount
* ColumnCount
* ColumnMetaData
* PrimaryKeys (Table Only)
* ForeignKeys (Table Only)
* SQL (Query Only)

**_Name_** - The name of the table as type string.

**_TableType_** - The type of the table as type string. Either 'TABLE' or 'QUERY'

**_RecordCount_** - The number of records in the table/query as type integer.

**_ColumnCount_** - The number of columns in the table/query as type integer.

**_ColumnMetaData_** - Holds meta data for each field in the table/query as a list of ColumnMeta named tuples. 

The ColumnMeta named tuple has values (Name, Type, Size) that store the column name (string), column type (string), and column size (integer). The utility can currently detect the following column types: 'Yes/No', 'Autonumber', 'LongInteger', 'Double', 'Date/Time', 'ShortText', and 'UNKNOWN'.
```
In:  solnDB.Tables['Awards'].ColumnMetaData
Out: [ColumnMeta(Name='awardID', Type='Autonumber', Size=4), ColumnMeta(Name='awardName', Type='ShortText', Size=255)] 
``` 

**_PrimaryKeys_** (Table Only) - A list of the table's primary key(s).

**_ForeignKeys_** (Table Only) - A list of the table's foreign keys as Relationship named tuples. 

**_SQL_** (Query Only) - 

### Public Methods


### Private and Protected Methods
