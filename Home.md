# Design Wiki for Storm Warriors

* [Dice Design](https://github.com/kents1/storm-warriors/wiki/Dice-Design)
* [Card Design](https://github.com/kents1/storm-warriors/wiki/Card-Design)
* [Hand Design](https://github.com/kents1/storm-warriors/wiki/Hand-Design)
* [Game Design](https://github.com/kents1/storm-warriors/wiki/Game-Design)
* [Game State Manager Design](https://github.com/kents1/storm-warriors/wiki/Game-State-Manager-Design)
* [Player Design](https://github.com/kents1/storm-warriors/wiki/Player-Design)
* [UI Design](https://github.com/kents1/storm-warriors/wiki/UI-Design)

`Main()`<br/> 
&nbsp;&nbsp;`--> new GameStateManager()`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`--> new Game()`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Dice`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Dice`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Set<Player>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Hand`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Set<Card>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Set<Card>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> new Deck()`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Set<Card>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> new Deck()`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--> Set<Card>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`--> new UI()`<br/>