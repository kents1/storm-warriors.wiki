A `Player` represents a single player within the `Game`.  A `Player` holds a current `Hand` of cards as well as the 3 Warrior `Card`s drawn at the start of the game.

A `Player` has the following actions
* `String name();`
* `Card drawCard(Deck deck, boolean isFaceUp);`
* `Hand hand();`
* `void updateHand(Deck deck);`
* `void playCard(Hand hand);`