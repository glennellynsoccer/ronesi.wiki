
# Table - Games

| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data Type) | [Data Type (Oracle)](Ref.Data Type Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| games | [id](Ref.Primary Key) | ID |  | text | string | VARCHAR2(11) | No
| games | [event_id](Table.Events) | Event |  | text | number | VARCHAR2(11) | No
| games | [org_id](Table.Organizations) | Organization |  | text | number | VARCHAR2(11) | Yes
| games | [park_id](Table.Parks) | Park |  | text | number | VARCHAR2(11) | No
| games | game_date | Date |  | select | date | DATE | No | is(date) | MM/DD/YYYY; calendar
| games | game_time | Time |  | text | string | VARCHAR2(8) | No
| games | game_field | Field |  | text | string | VARCHAR2(15) | Yes
| games | game_sex | Sex  |  | text | string | VARCHAR2(1) | No
| games | [rate_group_name](Table.Rates) | Age Group | U12 | select | string | VARCHAR2(15) | No | | 
| games | game_flight | flight | Platinum | text | string | VARCHAR2(12) | Yes
| games | game_home_team | Home | Barcelona | text | string | VARCHAR2(25) | No
| games | game_away_team | Away | Real Madrid | text | string | VARCHAR2(25) | No
| games | [ref_center_id](Table.Referees) | Center |  | text | string | VARCHAR2(6) | Yes
| games | [ref_ar1_id](Table.Referees) | AR1 |  | text | string | VARCHAR2(6) | Yes
| games | [ref_ar2_id](Table.Referees) | AR2 |  | text | string | VARCHAR2(6) | Yes
| games | game_comments |  |  | textarea | string | VARCHAR2(250) | Yes
