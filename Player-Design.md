A `Player` represents a single player within the `Game`.  A `Player` holds a current `Hand` of cards as well as the 3 Warrior `Card`s drawn at the start of the game.

A `Player` has the following actions
* `String getName();`
* `Card drawCard(Deck deck, boolean isFaceUp);`
* `void updateHand(Deck deck);`
* `void playCard(Hand hand);`