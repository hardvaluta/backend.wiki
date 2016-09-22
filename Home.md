Welcome to the backend wiki!

The backend can be accessed through philiplaine.com

** NOTE HTTPS is not supported **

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
* q_text
* answer_a
* answer_b
* answer_c
* answer_d
* correct_answer
* difficulty

# Routes

/user/{id} - Returns the user object with the corresponding id

/game/{id} - Returns the game object with the corresponding id

/sbuilder/questions/{id} - Returns the puzzle object with the corresponding id
