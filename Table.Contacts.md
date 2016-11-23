
# Table - Contacts

| Table | [Column](Ref.Column) | Label/Placeholder | [Input Type](Ref.Input Type) | [Data Type](Ref.Data Type) | [Data Type (Oracle)](Ref.Data Type Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--
| contacts | contact_id | ID | text | string | VARCHAR2(5) | No |  |  generated |
| contacts | contact_email | Email | text | string | VARCHAR2(50) | No | is(email) |
| contacts | org_id | Org | select | number | NUMBER(3,0) | No | | LOV from Organizations, show Org Name, save Org ID |
| contacts | contact_first_name | First Name | text | string | VARCHAR2(20) | No | 
| contacts | contact_last_name | Last Name | text | string | VARCHAR2(20) | No | 
| contacts | contact_title | Title | text | string | VARCHAR2(50) | Yes | 
| contacts | contact_primary_phone | Primary Phone | text | string | VARCHAR2(25) | No | | format 9.999.999.9999 |
| contacts | contact_secondary_phone | Secondary Phone | text | string | VARCHAR2(25) | Yes | | format 9.999.999.9999 |
