A `Card` represents a single playing card in Storm Warriors.

`WarriorCard`, `ElementCard`, `WeatherCard` and `ItemCard` are implementations of `Card`

A `Deck` is a sorted collection of `Card`s

`Deck` should support the following actions.

* `void shuffle();`
* `Card peek();`
* `Card take();`
* `void add(Card card);`