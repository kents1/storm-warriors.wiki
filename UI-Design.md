The `UI` represents the method of capturing input and displaying output to the user.  The `UI` is an `Observer` of the `Game` drawn `Card`s.

`UI` has the following actions
* `Player waitForPlayer();`
* `Set<Card> selectCards(Hand hand);`
* `void renderCard(Card card);`

`ConsoleUI` is an implementation of `UI` that reads and writes to the console.