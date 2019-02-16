The idea is to have some fixed components in the library, which can be customized by users. In this way we can achieve a good deal of customization while at the same time keeping a strong design in the battle system.

The users should only care about implementing their own combat rules and not about the 'lower-level' interaction between components. The library's responsability is to link everything together, forcing good patterns which can later be used to get for 'free' features like history, replays, tools for AI machine learning, etc.

### Overview of components

These are components whose behaviour can be partly defined by users. The interaction between them are established in the framework, but the output of such interactions is what characterizes each different battle system.

* Ability: the way for a creature to alter its surroundings
* Creature: entity able to carry on commands
* Diplomacy: relations between teams and creatures
* Environment: the context in which the battle takes place
* History: collection of events that happened at a given point in time
* Object: entity outside the control of any team
* Objective: goals to win the battle
* Randomness: provides a configurable degree of unpredictability
* Status: alteration of a creature's state
* Team: resources under a player's command
* Terrain: the way space is represented

Some components which do not provide option for customization.

* Event: encapsulates a change in the world 

## Components dependency graph

<pre>
  +------------+------+Environment                             Randomness       History
  |            |            +                                                      +
  |            |            |                                                      |
  |            |            |                                                      |
  |            |            |                                                      |
  v            v            v                                                      v
Object      Terrain        Team+---------+------------+                          Event
                            +            |            |
                            |            |            |
                            |            |            |
                            |            |            |
                            v            v            v
               +--------+Creature    Diplomacy    Objective
               |            +
               |            |
               |            |
               |            |
               v            v
             Status      Ability
</pre