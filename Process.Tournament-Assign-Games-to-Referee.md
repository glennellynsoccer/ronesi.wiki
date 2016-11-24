
# Process - Tournament Assign Games To Referee

* Tables - Events, Parks, Games, Referees, Tournament_Availability
* Columns - Games.*, Referee + Tournament_Availability
* Sort - Park, Field, Date, Time
* Format - online

# Input
* select from Events with Type=Tournament, sorted by date descending
* select From and To Dates

## More
* Popout - Available Referees
* Popout - hover Referee Name will show Referee available details, ranking, comments
* drag/drop Referee to assign Games