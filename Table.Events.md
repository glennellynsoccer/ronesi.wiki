
# Table - Events

| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data Type) | [Data Type (Oracle)](Ref.Data Type Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| events | [id](Ref.Primary Key) | ID |  | text | number | NUMBER(5,0) | No | | generated
| events | [org_id](Table.Orgs) | Org |  | select | number | NUMBER(3,0) | No | | LOV from Organizations, show Org Name, save Org ID
| events | event_name | Event |  | text | string | VARCHAR2(100) | No
| events | event_year | Year |  | select | number | NUMBER(4,0) | No | | current year or next year
| events | event_location | Location |  | text | string | VARCHAR2(100) | No
| events | event_website | Website |  | text | string | VARCHAR2(150) | Yes | | URL of tournament general info
| events | event_type | Type |  | select | string | VARCHAR2(20) | No | | Tournament or League
| events | event_rules | Rules |  | text | string | VARCHAR2(150) | Yes | | URL of tournament rules
| events | event_w9 | W9 |  | text | string | VARCHAR2(1) | Yes | | W9 pdf form if required
| events | event_independent_contractor | IC |  | text | string | VARCHAR2(1) | Yes | | IC pdf form if required
| events | event_self_addressed_envelope | Envelope |  | boolean | string | VARCHAR2(1) | Yes
| events | event_fri | Friday |  | select | date | DATE | Yes | is(date) | for Type Tournament only
| events | event_sat | Saturday |  | select | date | DATE | Yes | is(date) | for Type Tournament only
| events | event_sun | Sunday  |  | select | date | DATE | Yes | is(date) | for Type Tournament only
| events | event_mon | Monday |  | select | date | DATE | Yes | is(date) | for Type Tournament only
| events | event_start_date | Start Date  |  | select | date | DATE | Yes | is(date) | for Type League only
| events | event_end_date | End Date  |  | select | date | DATE | Yes | is(date) | for Type League only

# More
* allow cloning from existing Events (only 1 row is cloned)