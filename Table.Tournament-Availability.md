# Table - Tournament Availability

| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data Type) | [Data Type (Oracle)](Ref.Data Type Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| tournament availability | [id](Ref.Primary Key) | Tournament Availability ID |  | text | string | VARCHAR2(11) | No | | generated 
| tournament availability | [event_id](Table.Events) | Event |  | select| string | VARCHAR2(11)  | No | | from Events
| tournament availability | [ref_id](Table.Referees) | Referee |  | text | string | VARCHAR2(11) | No | | from Referees
| tournament availability | tavail_fri_from | Friday From Time |  | text | time | DATE | Yes | | show only if Event has Friday; 24HH:MM
| tournament availability | tavail_fri_to | Friday To Time |  | text | time | DATE | Yes | | show only if Event has Friday; 24HH:MM
| tournament availability | tavail_sat_from | Saturday From Time |  | text | time | DATE | Yes | | show only if Event has Saturday; 24HH:MM
| tournament availability | tavail_sat_to | Saturday To Time |  | text | time | DATE | Yes | | show only if Event has Saturday; 24HH:MM
| tournament availability | tavail_sun_from | Sunday From Time |  | text | time | DATE | Yes | | show only if Event has Sunday; 24HH:MM
| tournament availability | tavail_sun_to | Sunday To Time |  | text | time | DATE | Yes | | show only if Event has Sunday; 24HH:MM
| tournament availability | tavail_mon_from | Monday From Time |  | text | time | DATE | Yes | | show only if Event has Monday; 24HH:MM
| tournament availability | tavail_mon_to | Monday To Time |  | text | time | DATE | Yes | | show only if Event has Monday; 24HH:MM
| tournament availability | tavail_comments | Comments |  | textarea | string | VARCHAR2(250) | Yes | | 
