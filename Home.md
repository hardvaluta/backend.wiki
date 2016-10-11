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

## SentenceGame
* id
* text     [EX: "Jag gillar att spela *"  *=saknat ord(correct answer)]
* answer_a - Always the correct answer
* answer_b
* answer_c
* answer_d
* image_id
* difficulty

## GameType2
* id

# Routes

/user/create - Creates a new user
- username
- password


/user/authenticate - Signs user in
- username
- password


/user/{id} - Returns the user object with the corresponding id


/user/list - Lists all users


/user/{id}/challenge - Challenges a user
- context_id
- type


/game/{id} - Returns the game object with the corresponding id


/game/list - Lists all games


/game/{id}/accept - Accepts a challenge
- context_id


/game/{id}/decline - Declines a challenge
- context_id


/game/{id}/rounds - Returns GameType objects related to the round


/game/{id}/progress - Reports progress on the round
- correct


/image/{id} - Returns the image with the id.


/data/{id} - Returns an actual image file corresponding to the id