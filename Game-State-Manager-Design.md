The `GameStateManager` co-ordinates the game play mechanics with the user interface by running the `Game` and managing input and output to and from the user interface.

`GameStateManager` holds the game state of the current running `Game`.  It can be one of the following states
* WAITING_FOR_PLAYERS
* INITIALISING
* PLAYING
* ENDED

It has the following actions
* `void startGame() throws InsufficientPlayersException;`
* `void playTurn() throws InvalidGameStateException;`
* `void endTurn() throws InvalidGameStateException;`
* `void endGame();`