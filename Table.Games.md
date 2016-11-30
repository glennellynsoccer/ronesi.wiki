
# Table - Games


| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data-Type) | [Data Type (Oracle)](Ref.Data-Type-Oracle) | [Data Type (MySQL)](Ref.Data-Type-Mysql) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| games | id | ID |  | text | string | VARCHAR2(11) |  | No |  | 
| games | game_extid | Game External ID |  | text | string | VARCHAR2(11) |  | No |  | generated; make this more readable/predictable; eg. AA100001, AB100001, where AA= Org Initial or something
| games | event_id | Event ID |  | select | string |  |  |  |  | 
| games | park_id | Park |  | select | number | VARCHAR2(11) |  | No |  | 
| games | rate_id | Rate ID | U12 | select | string | VARCHAR2(15) |  |  |  | 
| games | game_date | Date | 42675 | text | date | DATE |  | No | is(date) | MM/DD/YYYY; calendar
| games | game_start_time | Start Time | 11:00am | text | string | VARCHAR2(8) |  | No |  | HH:MMam
| games | game_end_time | End Time | 12:30pm | text | string | VARCHAR2(8) |  | No |  | HH:MMam
| games | game_field | Field | A | text | string | VARCHAR2(15) |  | Yes |  | 
| games | game_sex | Sex | B | select | string | VARCHAR2(10) |  | No |  | B,G
| games | game_flight | flight | Platinum | text | string | VARCHAR2(12) |  | Yes |  | 
| games | game_home_team | Home | Barcelona | text | string | VARCHAR2(25) |  | No |  | 
| games | game_away_team | Away | Real Madrid | text | string | VARCHAR2(25) |  | No |  | 
| games | game_comments | Comments | from 10/11 13:00 | textarea | string | VARCHAR2(250) |  | Yes |  | 

# More
* allow import from xls

## Butchie
* 11/24 - added columns game_extid and event_org_id
* 11/25 - added columns Center/AR* confirm_send and confirm


## OJ
