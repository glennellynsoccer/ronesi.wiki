
# Table - Referee Assignments

| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data-Type) | [Data Type (Oracle)](Ref.Data-Type-Oracle) | [Data Type (MySQL)](Ref.Data-Type-Mysql) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| referee_assignments | id | ID |  | text | string | VARCHAR2(11) |  | No |  | 
| referee_assignments | game_id | Game |  | select | string |  |  | No |  | 
| referee_assignments | ref_id | Referee |  | select | string |  |  | No |  | 
| referee_assignments | refassign_type | Referee Assignment Type | Center, AR1, AR2 | text | string |  |  | Yes |  | 
| referee_assignments | refassign_offer_date | Referee Confirm Send | 42675 | text | string |  |  | Yes |  | When assignment was sent
| referee_assignments | refassign_response_date | Referee Confirm | 42675 | text | string |  |  | Yes |  | When referee responded
| referee_assignments | refassign_response | Referee Accept | Accepted/Rejected | text | string |  |  | Yes |  | 
| referee_assignments | refassign_pay | Referee Pay | 100, 500, 620, 1000, .. | select | string |  |  | No |  | 
