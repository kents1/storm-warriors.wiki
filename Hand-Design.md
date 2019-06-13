A `Hand` represents the current `Card`s in play for each `Player`.

A `Hand` has the following actions

* `void add(Card card);`
* `void place(Card card);`
* `void discard(Card card);`
* `void updateFrom(Deck deck);`
* `Set<Card> view();`