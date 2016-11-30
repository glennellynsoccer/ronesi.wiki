
# Table - Parks

| Table | [Column](Ref.Column) | Label/Placeholder | Examples | [Input Type](Ref.Input Type) | [Data Type](Ref.Data-Type) | [Data Type (Oracle)](Ref.Data-Type-Oracle) | [Data Type (MySQL)](Ref.Data-Type-Mysql) | Nullable | [Validation](Ref.Validation) | Comments
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--
| parks | id | ID |  | text | number | VARCHAR2(11) |  | No |  | generated
| parks | park_name | Park Name | Ackerman Park | text | string | VARCHAR2(100) |  | No |  | 
| parks | park_address | Park Address | 800 St. Charles Road, Glen Ellyn, IL | text | string | VARCHAR2(150) |  | No |  | 
| parks | park_map | Map | https://www.google.com/maps/place/Wheaton+Academy/@41.9009014,-88.1882266,17z/data=!3m1!4b1!4m5!3m4!1s0x880effe0df754739:0x1f2cb6723d54c45c!8m2!3d41.9009014!4d-88.1860379 | text | string | VARCHAR2(250) |  | No | valid URL | from google maps
| parks | park_field_map | Field Map | .../AckermanPark.pdf | text | string | VARCHAR2(150) |  | Yes |  | 

