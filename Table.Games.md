
# Table - Games

| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input-Type) | [Data Type](Ref.Data-Type) | [Data Type (Oracle)](Ref.Data-Type-Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| games | [id](Ref.Primary Key) | ID |  | text | string | VARCHAR2(11) | No | 
| games | game_extid_id | Game ID |  | text | string | VARCHAR2(11) | No |  | generated; make this more readable/predictable; eg. AA100001, AB100001, where AA= Org Initial or something
| games | [event_org_id](Table.Event_Orgs) | Event Orgs |  | text | number | VARCHAR2(11) | No
| games | [park_id](Table.Parks) | Park |  | text | number | VARCHAR2(11) | No
| games | game_date | Date | 11/01/2016 | select | date | DATE | No | is(date) | MM/DD/YYYY; calendar
| games | game_start_time | Start Time | 11:00am | text | string | VARCHAR2(8) | No | | HH:MMam
| games | game_end_time | End Time | 12:30pm | text | string | VARCHAR2(8) | No | | HH:MMam
| games | game_field | Field | A | text | string | VARCHAR2(15) | Yes
| games | game_sex | Sex  | B | select | string | VARCHAR2(10) | No | | B,G
| games | [rate_group_name](Table.Rates) | Age Group | U12 | select | string | VARCHAR2(15) | No | | 
| games | game_flight | flight | Platinum | text | string | VARCHAR2(12) | Yes
| games | game_home_team | Home | Barcelona | text | string | VARCHAR2(25) | No
| games | game_away_team | Away | Real Madrid | text | string | VARCHAR2(25) | No
| games | [ref_center_id](Table.Referees) | Center |  | text | string | VARCHAR2(6) | Yes
| games | [ref_ar1_id](Table.Referees) | AR1 |  | text | string | VARCHAR2(6) | Yes
| games | [ref_ar2_id](Table.Referees) | AR2 |  | text | string | VARCHAR2(6) | Yes
| games | game_comments | Comments | from 10/11 13:00 | textarea | string | VARCHAR2(250) | Yes
| games | game_center_confirm_send | Center Confirm Send | "date" | select | date | DATE | Yes | |
| games | game_ar1_confirm_send | AR1 Confirm Send | "date" | select | date | DATE | Yes | |
| games | game_ar2_confirm_send | AR2 Confirm Send | "date" | select | date | DATE | Yes | |
| games | game_center_confirm | Center Confirmed |  "date" | select | date | DATE | Yes | | 
| games | game_ar1_confirm | AR1 Confirmed |  "date" | select | date | DATE | Yes | | 
| games | game_ar2_confirm | AR2 Confirmed |  "date" | select | date | DATE | Yes | | 
| games | game_center_accept | Accept | Accept | select | text | string | VARCHAR2(1) | Yes | | "blank", Accept, Reject 
| games | game_ar1_accept | "blank"| Accept | select | text | string | VARCHAR2(1) | Yes | | "blank", Accept, Reject 
| games | game_ar2_accept | Reject | Accept | select | text | string | VARCHAR2(1) | Yes | | "blank", Accept, Reject 
# More
* allow import from xls

## Butchie
* 11/24 - added columns game_extid and event_org_id
* 11/25 - added columns Center/AR* confirm_send and confirm


## OJ
