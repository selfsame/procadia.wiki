A procedurally generated infinite roller coaster that progressively violates more known rules of VR to made you sick. The farther you get, the higher your score.

The track is a procedurally generated mesh along a spline generated on the fly.

Could be a multiplayer game, where the last person to take off their headset wins.

> Similar to [Infinite Runner](https://github.com/selfsame/procadia/wiki/Infinite-runner) but more perverse

## pros

* hilarious
* VR, which is what the cool kids are into
* collaborative. different people could provide different 'lengths' of track if we standardize the logic. A track length could be function such that f : 0…1 → Vector3 and we could just chain those.
* asset light. we could/should make additional 3d art to populate the world, but that would all be extra polish. the core does not depend on it.

## cons

* debugging will suck
* recent version of unity break oculus support in weird ways
* only have so many (2?) headsets to go around/collaborate with

## challenges

* ensure that players do not close their eyes. could have a basic DDR mechanic to force their eyes open.

## references

* https://www.youtube.com/watch?v=qMkg5p905Sc
* https://www.youtube.com/watch?v=9bicp18fgIA
* http://media.steampowered.com/apps/valve/2013/Team_Fortress_in_VR_GDC.pdf