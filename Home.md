##server.js
I'd suggest starting with the server. It's currently less than 100 lines, & has no real logic besides match making. Eventually it'll have to simulate games to verify no one's cheating, and feed cards one by one so one can't peek at their opponent's deck (also implies only sending full hand data when Precognition is cast)

##classes.js
Classes: Card, Player, Thing, Creature from Thing, Permanent from Thing, Weapon from Permanent, Shield from Permanent, Pillar from Permanent

_NB this only includes their constructors. I left method definitions in etg.js_

##actives.js
Big book of bad tricks. Sorted alphabetically except for shield actives because I was lazy, it solely contains a dictionary listing all actives

_NB I left helper functions in etg.js_

##etg.js
Constants followed by game logic followed by TargetFilter. General logic is mostly implemented as methods. Doing a quick search for instances of ".prototype." will give a general idea of how things interact & how the UI is meant to call into the engine

##etg.htm
PIXI works by having stages which you send to a renderer each frame. Each screen thus receives a different stage. Game logic is progressed by socket events and UI events. I'd suggest reading socket logic before UI logic, since the UI is more redundant, and thus less readable

UI state is currently held mostly in the variables myturn, discarding, targetingMode