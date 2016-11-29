
# Table - Referee Assignments

| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input-Type) | [Data Type](Ref.Data-Type) | [Data Type (Oracle)](Ref.Data-Type-Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| referee_assignments | id | ID |  | text | string | VARCHAR2(11) | No |  | 
| referee_assignments | game_id | Game |  | select | string |  | No |  | 
| referee_assignments | ref_id | Referee |  | select | string |  | No |  | 
| referee_assignments | refassign_type | Referee Assignment Type | Center, Assistant, .. | text | string |  |  |  | 
