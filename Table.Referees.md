
# Table - Referees


| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data-Type) | [Data Type (Oracle)](Ref.Data-Type-Oracle) | [Data Type (MySQL)](Ref.Data-Type-Mysql) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| referees | id | ID |  | text | string | VARCHAR2(11) |  | No |  | 
| referees | ref_email | Email | juandelacruz@gmail.com | text | string | VARCHAR2(50) |  | No | is(email) | 
| referees | ref_first_name | First Name | Juan | text | string | VARCHAR2(20) |  | No |  | 
| referees | ref_last_name | Last Name | dela Cruz | text | string | VARCHAR2(20) |  | No |  | 
| referees | ref_short_name | Short Name | deljua | text | string | VARCHAR2(8) |  | No |  | first 3chars of last and first names; only admin can see/update
| referees | ref_address | Address | 123 Main St | text | string | VARCHAR2(50) |  | No |  | 
| referees | ref_city | City | Glen Ellyn | text | string | VARCHAR2(50) |  | No |  | valid City from State
| referees | ref_state | State | IL | text | string | VARCHAR2(10) |  | No |  | valid State
| referees | ref_zip | ZIP | 60515 | text | string | VARCHAR2(10) |  | No |  | valid Zip for City State
| referees | ref_primary_phone | Primary Phone |  | text | string | VARCHAR2(25) |  | No |  | 1.999.999.9999
| referees | ref_secondary_phone | Secondary Phone |  | text | string | VARCHAR2(25) |  | Yes |  | 1.999.999.9999
| referees | ref_comfort_level_center | Comfort Level as Center | U14 | select | string | VARCHAR2(6) |  | No |  | U5, U6, ... U19, Adult
| referees | ref_comfort_level_ar | Comfort Level as AR | U19 | select | string | VARCHAR2(6) |  | No |  | U5, U6, ... U19, Adult
| referees | ref_prefered_age_min | Preferred Age Min | U8 | select | string | VARCHAR2(6) |  | No |  | U5, U6, ... U19, Adult
| referees | ref_prefered_age_max | Preferred Age Max | U14 | select | string | VARCHAR2(6) |  | No |  | U5, U6, ... U19, Adult
| referees | ref_assignor_max_age | Max Age | U19 | text | string | VARCHAR2(15) |  | Yes |  | only admin can see/update
| referees | ref_assignor_rating | Rating | A | select | string | VARCHAR2(3) |  | Yes |  | A,B,C,New; only admin can see/update
| referees | ref_active | Active | Y | select | boolean | VARCHAR2(1) |  | Yes |  | Y or N; only admin can see/update
