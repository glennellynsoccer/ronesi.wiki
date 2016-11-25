# Process - Send Email Referee Games

* Tables - Referees, Games, Events, Parks
* Columns - Games.*, Referee Name, Event Name

# Input
* Select from Events, sorted by date descending
* Subject - includes Event Name, plus additional input
* Body - 
* Signature -

# Procedure
* send individual email to referees with assigned games and not yet confirmed
* send individual email based on columns game_*_confirm_send (date when confirmation sent) and game_*_confirm (date when center/ar confirmed)
* each email to include pdf of assigned games
* ask each referee to confirm/reject (online) within 24 hours
* update colunmn game_*_confirm_send 


