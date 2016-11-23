
# Table - Parks

| Table | [Column](Ref.Column) | Label/Placeholder | [Input Type](Ref.Input Type) | [Data Type](Ref.Data Type) | [Data Type (Oracle)](Ref.Data Type Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--
| parks | park_id |  | text | number | NUMBER(6,0) | No | | generated
| parks | park_name |  | text | string | VARCHAR2(100) | No
| parks | park_address |  | text | string | VARCHAR2(150) | No
| parks | park_map |  | text | string | VARCHAR2(150) | No | valid URL | from google maps
| parks | park_field_map |  | text | string | VARCHAR2(150) | Yes
