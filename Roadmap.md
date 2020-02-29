#  Weasel roadmap

This document defines a high level roadmap for weasel development.

## Next features

- #### Support for status effects.

## Items under consideration

- #### Statistics for teams.

- #### Graveyard for defeated creatures / objects.

- #### More system metrics.

- #### An example featuring play over network with a server and a client.

## Items discarded

- #### Labels for entities.
  The same functionality can be expressed with long lasting effects.

- #### Event to transform a creature into another one. 
  It can be done by altering / regenerating a creature's statistics and abilities.

- #### Replace usage of HashMaps with sorted vectors.
  Fixed iteration order consistency by switching to IndexMaps.

- #### A function in `RoundsRules` to fire events in between rounds.
  Redundant. `on_round_end`/`on_round_start` do the same thing. 
