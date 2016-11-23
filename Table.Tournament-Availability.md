# Table - Tournament Availability

| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data Type) | [Data Type (Oracle)](Ref.Data Type Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| tournament availability | [id](Ref.Primary Key) | Tournament Availability ID |  | text | string | VARCHAR2(8) | No | | generated 
| tournament availability | [event_id](Table.Events) | Event ID |  | select| string | VARCHAR2(6) | No | | from Referee
| tournament availability | ref_email | Email |  | text | string | VARCHAR2(50) | Yes
| tournament availability | ref_first_name | First Name |  | text | string | VARCHAR2(20) | No
| tournament availability | ref_last_name | Last Name |  | text | string | VARCHAR2(20) | No
| tournament availability | ref_short_name | Short Name |  | text | string | VARCHAR2(8) | No
| tournament availability | ref_city | City |  | text | string | VARCHAR2(50) | Yes
| tournament availability | ref_state | State |  | text | string | VARCHAR2(10) | Yes
| referees | ref_zip | ZIP |  | text | string | VARCHAR2(10) | Yes
| referees | ref_primary_phone | Primary Phone |  | text | string | VARCHAR2(25) | Yes
| referees | ref_secondary_phone | Secondary Phone |  | text | string | VARCHAR2(25) | Yes
| referees | ref_comfort_level_ref |  |  | text | string | VARCHAR2(12) | Yes
| referees | ref_comfort_level_ar |  |  | text | string | VARCHAR2(12) | Yes
| referees | ref_prefered_age |  |  | text | string | VARCHAR2(15) | Yes
| referees | ref_assignor_max_age |  |  | text | string | VARCHAR2(15) | Yes
| referees | ref_assignor_rating |  |  | text | string | VARCHAR2(10) | Yes
| referees | ref_active |  |  | text | string | VARCHAR2(1) | Yes
