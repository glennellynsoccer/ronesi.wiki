# Table - Tournament Availability

| Table | [Column](Ref.Column) | Label/Placeholder | [Input Type](Ref.Input Type) | [Data Type](Ref.Data Type) | [Data Type (Oracle)](Ref.Data Type Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--
| referees | id | Referee ID | text | string | VARCHAR2(6) | No | | from Referee
| referees | ref_id | Referee ID | text | string | VARCHAR2(6) | No | | from Referee
| referees | ref_email | Email | text | string | VARCHAR2(50) | Yes
| referees | ref_first_name | First Name | text | string | VARCHAR2(20) | No
| referees | ref_last_name | Last Name | text | string | VARCHAR2(20) | No
| referees | ref_short_name | Short Name | text | string | VARCHAR2(8) | No
| referees | ref_city | City | text | string | VARCHAR2(50) | Yes
| referees | ref_state | State | text | string | VARCHAR2(10) | Yes
| referees | ref_zip | ZIP | text | string | VARCHAR2(10) | Yes
| referees | ref_primary_phone | Primary Phone | text | string | VARCHAR2(25) | Yes
| referees | ref_secondary_phone | Secondary Phone | text | string | VARCHAR2(25) | Yes
| referees | ref_comfort_level_ref |  | text | string | VARCHAR2(12) | Yes
| referees | ref_comfort_level_ar |  | text | string | VARCHAR2(12) | Yes
| referees | ref_prefered_age |  | text | string | VARCHAR2(15) | Yes
| referees | ref_assignor_max_age |  | text | string | VARCHAR2(15) | Yes
| referees | ref_assignor_rating |  | text | string | VARCHAR2(10) | Yes
| referees | ref_active |  | text | string | VARCHAR2(1) | Yes
