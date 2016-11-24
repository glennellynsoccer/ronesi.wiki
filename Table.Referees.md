
# Table - Referees

| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data Type) | [Data Type (Oracle)](Ref.Data Type Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| referees | [id](Ref.Primary Key) | ID |  | text | string | VARCHAR2(6) | No
| referees | ref_email | Email | juandelacruz@gmail.com | text | string | VARCHAR2(50) | No | is(email) 
| referees | ref_first_name | First Name | Juan | text | string | VARCHAR2(20) | No
| referees | ref_last_name | Last Name | dela Cruz | text | string | VARCHAR2(20) | No
| referees | ref_short_name | Short Name | juadel | text | string | VARCHAR2(8) | No | | first 3chars of first and last name, only admin can see/update
| referees | ref_city | City | Glen Ellyn | text | string | VARCHAR2(50) | No | valid City from State
| referees | ref_state | State | IL | text | string | VARCHAR2(10) | No | | valid State
| referees | ref_zip | ZIP | 60515 | text | string | VARCHAR2(10) | No | | valid Zip for City State
| referees | ref_primary_phone | Primary Phone |  | text | string | VARCHAR2(25) | No | | 1.999.999.999 
| referees | ref_secondary_phone | Secondary Phone |  | text | string | VARCHAR2(25) | Yes | | 1.999.999.9999
| referees | ref_comfort_level_center | Comfort Level as Center | U14 | text | string | VARCHAR2(12) | No
| referees | ref_comfort_level_ar | Conmfort Level as AR  | U19 | text | string | VARCHAR2(12) | No
| referees | ref_prefered_age | Preferred Age Groups | U8 to U14  | text | string | VARCHAR2(15) | No
| referees | ref_assignor_max_age | Max Age | U19 | text | string | VARCHAR2(15) | Yes | | 
| referees | ref_assignor_rating | Rating |  | text | string | VARCHAR2(10) | Yes | | A,B,C,N; only admin can see/update
| referees | ref_active |  |  | text | string | VARCHAR2(1) | Yes
