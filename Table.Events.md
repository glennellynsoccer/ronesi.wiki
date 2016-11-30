
# Table - Events


| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data-Type) | [Data Type (Oracle)](Ref.Data-Type-Oracle) | [Data Type (MySQL)](Ref.Data-Type-Mysql) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| events | id | ID |  | text | number | VARCHAR2(11) |  | No |  | generated
| events | org_id | Org |  | select | number | VARCHAR2(11) |  | No |  | LOV from Organizations, show Org Name, save Org ID
| events | event_name | Event | Hawks Cup | text | string | VARCHAR2(100) |  | No |  | 
| events | event_year | Year | 2016 | select | number | NUMBER(4,0) |  | No |  | current year or next year
| events | event_location | Location | Oak Brook, IL | text | string | VARCHAR2(100) |  | No |  | 
| events | event_website | Website | http://www.usaunitedsocceracademy.com/Hawks-Cup-Spring/ | text | string | VARCHAR2(150) |  | Yes |  | URL of tournament general info
| events | event_type | Type | Tournament | select | string | VARCHAR2(20) |  | No |  | Tournament or League
| events | event_rules | Rules | http://www.usaunitedsocceracademy.com/Hawks-Cup-Spring/general_rules.php | text | string | VARCHAR2(150) |  | Yes |  | URL of tournament rules
| events | event_w9 | W9 | .../W9.pdf | text | string | VARCHAR2(1) |  | Yes |  | W9 pdf form if required
| events | event_independent_contractor | IC | .../IC_Form.pdf | text | string | VARCHAR2(1) |  | Yes |  | IC pdf form if required
| events | event_self_addressed_envelope | Envelope | Y | select | string | VARCHAR2(1) |  | Yes |  | Y or N (default N)
| events | event_fri | Friday |  | select | date | DATE |  | Yes | is(date) | for Type Tournament only; MM/DD/YYY; calendar
| events | event_sat | Saturday |  | select | date | DATE |  | Yes | is(date) | for Type Tournament only; MM/DD/YYY; calendar
| events | event_sun | Sunday |  | select | date | DATE |  | Yes | is(date) | for Type Tournament only; MM/DD/YYY; calendar
| events | event_mon | Monday |  | select | date | DATE |  | Yes | is(date) | for Type Tournament only; MM/DD/YYY; calendar
| events | event_start_date | Start Date |  | select | date | DATE |  | Yes | is(date) | for Type League only; MM/DD/YYY; calendar
| events | event_end_date | End Date |  | select | date | DATE |  | Yes | is(date) | for Type League only; MM/DD/YYY; calendar

# More
* allow cloning from existing Events (only 1 row is cloned)