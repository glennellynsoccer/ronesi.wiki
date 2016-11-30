# Table - League Availability


| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data-Type) | [Data Type (Oracle)](Ref.Data-Type-Oracle) | [Data Type (MySQL)](Ref.Data-Type-Mysql) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| league_availability | id | ID |  | text | string | VARCHAR2(11) |  | No |  | generated
| league_availability | event_id | Event |  | select | string | VARCHAR2(11) |  | No |  | from Events
| league_availability | ref_id | Referee |  | select | string | VARCHAR2(11) |  | No |  | from Referees
| league_availability | lavail_date | date | 42689 | select | date | DATE |  | Yes |  | within Event start and end date; MM/DD/YYYY; calendar
| league_availability | lavail_from | From Time | 12:00pm | text | time | DATE |  | Yes |  | HH:MMam; or dropdown 07:00 to 22:00, increments 30mins
| league_availability | lavail_to | To Time | 9:00pm | text | time | DATE |  | Yes |  | HH:MMam; or dropdown 07:00 to 22:00, increments 30mins
| league_availability | lavail_comments | Comments | i have a game at 5:00pm | textarea | string | VARCHAR2(250) |  | Yes |  | 

# More
* the from/to time entry can be arranged so Label/Placeholder may change or wont be repetitive