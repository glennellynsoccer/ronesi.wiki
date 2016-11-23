
# Table - Events

| Table | [Column](Ref.Column) | Label/Placeholder | [Input Type](Ref.Input Type) | [Data Type](Ref.Data Type) | [Data Type (Oracle)](Ref.Data Type Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--
| events | event_id |  | text | number | NUMBER(5,0) | No
| events | org_id |  | text | number | NUMBER(3,0) | No
| events | event_name |  | text | string | VARCHAR2(100) | No
| events | event_year |  | text | number | NUMBER(4,0) | No
| events | event_location |  | text | string | VARCHAR2(100) | No
| events | event_type |  | text | string | VARCHAR2(20) | No
| events | event_fri |  | text | date | DATE | Yes
| events | event_sat |  | text | date | DATE | Yes
| events | event_sun |  | text | date | DATE | Yes
| events | event_mon |  | text | date | DATE | Yes
| events | event_website |  | text | string | VARCHAR2(150) | Yes
| events | event_rules |  | text | string | VARCHAR2(150) | Yes
| events | event_w9 |  | text | string | VARCHAR2(1) | Yes
| events | event_independent_contractor |  | text | string | VARCHAR2(1) | Yes
| events | event_self_addressed_envelope |  | text | string | VARCHAR2(1) | Yes
| events | event_start_date |  | text | date | DATE | No
| events | event_end_date |  | text | date | DATE | No
