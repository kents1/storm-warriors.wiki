A `Game` represents a currently running game with 0 or more `Player`s

`Game` holds a `Deck` for the Storm Warriors and a `Deck` of the game play cards.

`Game` has the following actions
* `void addPlayer(Player player);`
* `boolean isReadyToPlay();`
* `void prepareGame() throws InsufficientPlayersException;`
* `void playTurn() throws InvalidGameStateException;`

`BaseDeckGame` is an implementation of `Game` using the base `Deck`