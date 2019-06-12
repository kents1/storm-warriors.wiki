There are two kinds of die in play for this game, an 8-sided and a 20-sided.

They should support the following actions.

`int roll();`

An `AbstractDie` could be used to capture the common aspects with two concrete classes `EightSidedDie` and `TwentySidedDie`, implementing a `Rollable` interface for the supported actions.