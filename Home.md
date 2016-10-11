Welcome to the backend wiki!

The backend can be accessed through philiplaine.com

# Model

## User
* id
* username
* score

## Game
* id
* player1
* player2
* type
* declined
* finished
* rounds

## Image
* id
* height
* width
* description

## Sentence - 1
* id
* text     [EX: "Jag gillar att spela *"  *=saknat ord(correct answer)]
* answer_a - Always the correct answer
* answer_b
* answer_c
* answer_d
* image_id
* difficulty

## Memory - 2
* id
* text_1
* image_1
* text_2
* image_2
* text_3
* image_3
* text_4
* image_4
* text_5
* image_5
* text_6
* image_6

# Routes

POST /user/create - Creates a new user
- username
- password
<br/>

POST /user/authenticate - Signs user in
- username
- password
<br/>

GET /user/{id} - Returns the user object with the corresponding id
<br/>

GET /user/all - Lists all users
<br/>

POST /user/{id}/challenge - Challenges a user
- context_id
- type
<br/>

GET /game/{id} - Returns the game object with the corresponding id
<br/>

GET /game/list - Lists all the users games
- context_id
<br/>

POST /game/{id}/accept - Accepts a challenge
- context_id
<br/>

POST /game/{id}/decline - Declines a challenge
- context_id
<br/>

GET /game/{id}/rounds - Returns GameType objects related to the round
<br/>

POST /game/{id}/progress - Reports progress on the round
- correct
<br/>

GET /type/{id}
- count
<br/>

GET /image/{id} - Returns the image with the id.
<br/>

GET /data/{id} - Returns an actual image file corresponding to the id
<br/>