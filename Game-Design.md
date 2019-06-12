A `Game` represents a currently running game with 0 or more `Player`s

`Game` has the following actions
* `void addPlayer(Player player);`
* `boolean isReadyToPlay();`
* `void playTurn();`

`BaseDeckGame` is an implementation of `Game` using the base `Deck`