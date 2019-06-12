A `Game` represents a currently running game with 0 or more `Player`s.  The `Game` `Card`s are `Observable` by the `UI`.

`Game` holds a `Deck` for the Storm Warriors and a `Deck` of the game play cards.

`Game` has the following actions
* `void add(Player player);`
* `boolean isReadyToPlay();`
* `initialiseGame();`
* `void updateHand();`
* `void apply(Card card);`
* `Player currentPlayer();`

`BaseDeckGame` is an implementation of `Game` using the base `Deck`