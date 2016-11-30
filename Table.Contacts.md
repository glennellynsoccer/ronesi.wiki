
# Table - Contacts

| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data-Type) | [Data Type (Oracle)](Ref.Data-Type-Oracle) | [Data Type (MySQL)](Ref.Data-Type-Mysql) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| contacts | id | ID |  | text | string | VARCHAR2(11) |  | No |  | generated
| contacts | contact_email | Email | johnsmith@gmail.com | text | string | VARCHAR2(50) |  | No | is(email) | 
| contacts | org_id | Org |  | select | number | VARCHAR2(11) |  | No |  | LOV from Organizations, show Org Name, save Org ID
| contacts | contact_first_name | First Name | John | text | string | VARCHAR2(20) |  | No |  | 
| contacts | contact_last_name | Last Name | Smith | text | string | VARCHAR2(20) |  | No |  | 
| contacts | contact_title | Title | Athletic Directory | text | string | VARCHAR2(50) |  | Yes |  | 
| contacts | contact_primary_phone | Primary Phone |  | phone | string | VARCHAR2(25) |  | No |  | 1.999.999.999
| contacts | contact_secondary_phone | Secondary Phone |  | phone | string | VARCHAR2(25) |  | Yes |  | 1.999.999.9999
