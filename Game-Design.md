A `Game` represents a currently running game with 0 or more `Player`s.

`Game` holds a `Deck` for the Storm Warriors and a `Deck` of the game play cards.

`Game` has the following actions
* `void add(Player player);`
* `boolean isReadyToPlay();`
* `initialise();`
* `Player currentPlayer();`

`BaseDeckGame` is an implementation of `Game` using the base `Deck`