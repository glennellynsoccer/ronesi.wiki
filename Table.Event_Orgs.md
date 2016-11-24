# Table - Event_Orgs

| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data Type) | [Data Type (Oracle)](Ref.Data Type Oracle) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| event_orgs | [id](Ref.Primary Key) | ID |  | text | number | VARCHAR2(11) | No | | generated
| event_orgs | [event_id](Table.Events) | Events |  | select | number | VARCHAR2(11) | No | | LOV from Organizations, show Event Name, save Event ID
| event_orgs | [org_id](Table.Orgs) | Org |  | select | number | VARCHAR2(11) | No | | LOV from Organizations, show Org Name, save Org ID

# More
* Single Event with Multiple Orgs  