# Table - Tournament Availability


| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data-Type) | [Data Type (Oracle)](Ref.Data-Type-Oracle) | [Data Type (MySQL)](Ref.Data-Type-Mysql) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| tournament_availability | id | ID |  | text | string | VARCHAR2(11) |  | No |  | generated
| tournament_availability | event_id | Event |  | select | string | VARCHAR2(11) |  | No |  | from Events
| tournament_availability | ref_id | Referee |  | select | string | VARCHAR2(11) |  | No |  | from Referees
| tournament_availability | tavail_fri_from | Friday From Time | 5:00pm | text | time | DATE |  | Yes |  | show only if Event has Friday; HH:MMam; or dropdown 07:00 to 22:00, increments 30mins
| tournament_availability | tavail_fri_to | Friday To Time | 9:00pm | text | time | DATE |  | Yes |  | show only if Event has Friday; HH:MMam; or dropdown 07:00 to 22:00, increments 30mins
| tournament_availability | tavail_sat_from | Saturday From Time | 12:00pm | text | time | DATE |  | Yes |  | show only if Event has Saturday; HH:MMam; or dropdown 07:00 to 22:00, increments 30mins
| tournament_availability | tavail_sat_to | Saturday To Time | 10:00pm | text | time | DATE |  | Yes |  | show only if Event has Saturday; HH:MMam; or dropdown 07:00 to 22:00, increments 30mins
| tournament_availability | tavail_sun_from | Sunday From Time | 08:00am | text | time | DATE |  | Yes |  | show only if Event has Sunday; HH:MMam; or dropdown 07:00 to 22:00, increments 30mins
| tournament_availability | tavail_sun_to | Sunday To Time | 1:00pm | text | time | DATE |  | Yes |  | show only if Event has Sunday; HH:MMam; or dropdown 07:00 to 22:00, increments 30mins
| tournament_availability | tavail_mon_from | Monday From Time |  | text | time | DATE |  | Yes |  | show only if Event has Monday; HH:MMam; or dropdown 07:00 to 22:00, increments 30mins
| tournament_availability | tavail_mon_to | Monday To Time |  | text | time | DATE |  | Yes |  | show only if Event has Monday; HH:MMam; or dropdown 07:00 to 22:00, increments 30mins
| tournament_availability | tavail_comments | Comments | my daughter plays for Team Chicago U13 Girls | textarea | string | VARCHAR2(250) |  | Yes |  | 

# More
* the from/to time entry can be arranged so Label/Placeholder may change or wont be repetitive
* show actual dates from Events during add/update/delete
