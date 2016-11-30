
# Table - Rates


| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data-Type) | [Data Type (Oracle)](Ref.Data-Type-Oracle) | [Data Type (MySQL)](Ref.Data-Type-Mysql) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| rates | id | ID |  | text | number | VARCHAR2(11) |  | No |  | generated
| rates | event_id | Event |  | select | number | VARCHAR2(11) |  | No |  | LOV from Events, show Event Name, save Event ID
| rates | rate_group_name | Group | U16 | text | string | VARCHAR2(30) |  | No |  | 
| rates | rate_center | Center | 40 | text | number | NUMBER(5,2) |  | No |  | ##9.99
| rates | rate_ar | Asst Referee | 25 | text | number | NUMBER(5,2) |  | No |  | ##9.99
| rates | rate_duration | Duration | 2x35 | select | string | VARCHAR2(10) |  | No |  | 2x10, 2x20, 2x25, 2x30, 2x35, 2x40, 2x45
| rates | rate_number_ref | # of Refs | 3 | select | string | VARCHAR2(1) |  | No |  | 1, 2 or 3

# More

* allow cloning from existing Rates for a specific Event (multi rows are cloned)
