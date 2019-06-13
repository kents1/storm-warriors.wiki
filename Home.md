# Design Wiki for Storm Warriors

* [Dice Design](https://github.com/kents1/storm-warriors/wiki/Dice-Design)
* [Card Design](https://github.com/kents1/storm-warriors/wiki/Card-Design)
* [Deck Design](https://github.com/kents1/storm-warriors/wiki/Deck-Design)
* [Hand Design](https://github.com/kents1/storm-warriors/wiki/Hand-Design)
* [Game Design](https://github.com/kents1/storm-warriors/wiki/Game-Design)
* [Game State Manager Design](https://github.com/kents1/storm-warriors/wiki/Game-State-Manager-Design)
* [Input Handler Design](https://github.com/kents1/storm-warriors/wiki/Input-Handler-Design)
* [Player Design](https://github.com/kents1/storm-warriors/wiki/Player-Design)
* [UI Design](https://github.com/kents1/storm-warriors/wiki/UI-Design)

`Main()`<br/> 
&nbsp;&nbsp;`--> new GameStateManager()`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`--> new Game()`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Dice` (8 sided)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Dice` (20 sided)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Set<Player>` (players)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Hand`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Set<Card>` (game pack cards)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Set<Card>` (warriors)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> new Deck()` (warriors)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Set<Card>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> new Deck()` (game pack)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Set<Card>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`--> new UI()`<br/>