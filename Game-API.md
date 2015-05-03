# Json API

* Create Game

Http method: POST
Url: /games 

Request:
{
 "isWhite":<color of the player>
 "time":<length of the game>
}

Response:
{
 "gameId":<id>
}

* Update Game
Http POST
Url: /games/<id>

Request
{
"white":<player id>,
 "black":<player id>,
 "status":<game status>:New, On Hold, Pending, In progress, Finished 
 "start_time":<game start>
 "initial_time":<initial time of game>
 "white_time":<remaining time>,
 "black_time":<remaining time>,
 "result":<game result>:0.5:0.5, 1:0, 0:1
}

Response
Http OK, any error

* Delete Game

Http DELETE
Url /games/<id>

* Get game

Request
HTTP GET
Url: /games/id

Response
{
 "white":<player id>,
 "black":<player id>,
 "status":<game status>,
 "start_time":<game start>
 "initial_time":<initial time of game>
 "white_time":<remaining time>,
 "black_time":<remaining time>,
 "result":<game result>
}