A `Game` represents a currently running game with 0 or more `Player`s

`Game` holds a `Deck` for the Storm Warriors and a `Deck` of the game play cards.

`Game` has the following actions
* `void addPlayer(Player player);`
* `boolean isReadyToPlay();`
* `void playTurn() throws InvalidGameStateException;`
* `Card drawCard(CardType cardType, boolean isFaceUp);`

`BaseDeckGame` is an implementation of `Game` using the base `Deck`