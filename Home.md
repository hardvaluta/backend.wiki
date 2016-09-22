Welcome to the backend wiki!

# Model

## User
* id
* username
* score

## Game
* id
* player1
* player2

## Question
* id
* text
* answers - [String]

# Routes

/user/{id} - Returns the user object with the corresponding id

/game/{id} - Returns the game object with the corresponding id
