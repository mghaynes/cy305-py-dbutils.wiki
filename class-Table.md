## Overview
The Table class is used to store metadata for a table or query. 

## Instantiation
Tables are instantiated when the database is created. 

## Class Variables and Methods
**Variables**
* Name
* TableType
* RecordCount
* ColumnCount
* ColumnMetaData
* PrimaryKeys (Table Only)
* ForeignKeys (Table Only)
* SQL (Query Only)

**Methods**
* GetRecords
* GetLookups
* GetFields
* GetTypes
* GetSizes

## Class Variables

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

**_ForeignKeys_** (Table Only) - A list of the table's foreign keys as Relationship named tuples. See the [DataBase class page](https://github.com/mghaynes/cy305-py-dbutils/wiki/class-DataBase) for more on the Relationship named tuple.

**_SQL_** (Query Only) - The SQL string associated with a query.

### Public Methods
**_GetRecords_** - Returns a list of all records in a table/query.

**_GetLookups(fieldName)_** - Takes as input a fieldName string. Returns a Lookup named tuple. A Lookup tuple contains the following fields: DisplayControl, RowSourceType, RowSource, BoundColumn, ColumnCount, ColumnWidths, LimitToList.

_DisplayControl_ = ['Combo box' | 'List box' | 'Text box']

_RowSourceType_ = ['Table/Query' | 'Value List' | 'Field List']

_RowSource_  = String

Note: for RowSourceType='Table/Query', RowSource returns the lookup table. For 'Value List' it returns the user defined lookup list.

_BoundColumn_ = Integer

_ColumnCount_ = Integer

_ColumnWidths_ = String
Note: Column widths separated by ';'. Column widths given in twips (twentieth of an inch point). 1 inch = 1440 twips and 1 centimeter = 567 twips.

_LimitToList_ = [True | False]
```
In:  GetLookups('soldierTrained')
Out: Lookup(DisplayControl='Combo box', RowSourceType='Table/Query', RowSource='SoldierNames', BoundColumn=1, ColumnCount=2, ColumnWidths='0;1440', LimitToList=True)
```
**_GetFields_** - Returns a list of column names in a table/query.

**_GetTypes_** - Returns a list of column types in a table/query. 

**_GetSizes_** - Returns a list of column sizes in a table/query.

### Private and Protected Methods
There may be private and protected variables and methods. Use of these variable and methods is beyond the scope of this documentation. The private and protected methods are not designed to be used by end users.