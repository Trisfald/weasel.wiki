The idea is to have some fixed components in the library, which can be customized by users. In this way we can achieve a good deal of customization while at the same time keeping a strong design in the battle system.

The users should only care about implementing their own combat rules and not about the 'lower-level' interaction between components. The library's responsability is to link everything together, forcing good patterns which can later be used to get for 'free' features like history, replays, tools for AI machine learning, etc.

## Components dependency graph