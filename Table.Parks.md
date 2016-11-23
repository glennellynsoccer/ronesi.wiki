
# Table - Parks

| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data Type) | [Data Type (Oracle)](Ref.Data Type Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| parks | [id](Ref.Primary Key) | ID |  | text | number | NUMBER(6,0) | No | | generated
| parks | park_name | Park Name |  | text | string | VARCHAR2(100) | No
| parks | park_address | Park Address |  | text | string | VARCHAR2(150) | No
| parks | park_map | Map |  | text | string | VARCHAR2(150) | No | valid URL | from google maps
| parks | park_field_map | Field Map |  | text | string | VARCHAR2(150) | Yes
