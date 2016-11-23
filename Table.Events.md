
# Table - Events

| Table | [Column](Ref.Column) | Label/Placeholder | [Input Type](Ref.Input Type) | [Data Type](Ref.Data Type) | [Data Type (Oracle)](Ref.Data Type Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--
| events | event_id | ID | text | number | NUMBER(5,0) | No
| events | org_id | Org | select | number | NUMBER(3,0) | No | | LOV from Organizations, show Org Name, save Org ID
| events | event_name | Event | text | string | VARCHAR2(100) | No
| events | event_year | Year | text | number | NUMBER(4,0) | No
| events | event_location | Location | text | string | VARCHAR2(100) | No
| events | event_website | Website | text | string | VARCHAR2(150) | Yes
| events | event_type | Type | text | string | VARCHAR2(20) | No
| events | event_rules | Rules | text | string | VARCHAR2(150) | Yes
| events | event_w9 | W9 | text | string | VARCHAR2(1) | Yes
| events | event_independent_contractor | IC | text | string | VARCHAR2(1) | Yes
| events | event_self_addressed_envelope | Envelope | boolean | string | VARCHAR2(1) | Yes
| events | event_fri | Friday | text | date | DATE | Yes
| events | event_sat | Saturday | text | date | DATE | Yes
| events | event_sun | Sunday  | text | date | DATE | Yes
| events | event_mon | Monday | text | date | DATE | Yes
| events | event_start_date | Start Date  | text | date | DATE | No
| events | event_end_date | End Date  | text | date | DATE | No
