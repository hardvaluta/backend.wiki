Welcome to the backend wiki!

# Model

## User
* id
* username
* score
* games

## Game
* id
* player1
* player2

## Question
* id
* text
* answer_a - Always the correct answer
* answer_b
* answer_c
* answer_d
* image_id
* difficulty

# Routes

The backend can be accessed through philiplaine.com

** NOTE HTTPS is not supported **

/user/{id} - Returns the user object with the corresponding id

/game/{id} - Returns the game object with the corresponding id

/question/{difficulty}/{id} - Returns the puzzle object with the corresponding difficulty and id

/image/{id} - Returns the image with the id.
