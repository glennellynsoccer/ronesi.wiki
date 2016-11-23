
# Table - Games

| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data Type) | [Data Type (Oracle)](Ref.Data Type Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| games | [id](Ref.Primary Key) |  |  | text | string | VARCHAR2(8) | No
| games | [event_id](Table.Events) |  |  | text | number | NUMBER(5,0) | No
| games | game_date |  |  | text | date | DATE | No
| games | game_time |  |  | text | string | VARCHAR2(8) | No
| games | game_field |  |  | text | string | VARCHAR2(15) | No
| games | game_bg |  |  | text | string | VARCHAR2(1) | Yes
| games | [rate_group_name](Table.Rates) |  |  | text | string | VARCHAR2(15) | No
| games | game_flight |  |  | text | string | VARCHAR2(12) | Yes
| games | game_type |  |  | text | string | VARCHAR2(15) | Yes
| games | game_home_team |  |  | text | string | VARCHAR2(25) | No
| games | game_away_team |  |  | text | string | VARCHAR2(25) | No
| games | [ref_center_id](Table.Referees) |  |  | text | string | VARCHAR2(6) | Yes
| games | [ref_ar1_id](Table.Referees) |  |  | text | string | VARCHAR2(6) | Yes
| games | [ref_ar2_id](Table.Referees) |  |  | text | string | VARCHAR2(6) | Yes
| games | [park_id](Table.Parks) |  |  | text | number | NUMBER(6,0) | Yes
| games | game_comments |  |  | text | string | VARCHAR2(30) | Yes
