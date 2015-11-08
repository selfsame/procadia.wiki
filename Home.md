# Meeting Notes

## Saturday
* Good discussion on what this game means

  * traditional video games constantly using simulated physical pain as a fun mechanic (headshot!)

  * VR designers try to avoid motion sickness, because they want to simulate things we would never submit ourselves to.

  * this game is a simulation of an infinite roller coaster.  At some point the player should realize that they volunteered to subject themselves to something horrible _because it was a simulation_.  Why are we constantly doing this in games?

* Whiteboard session about technical breakdown of features, no consensus on how track/biome generation should work but agreed to start on the track generator.

* Unity project in the repo
  * we will be using a generic ```hook``` component to run code in various namespaces. 
    * This is the only tracked dll, will keep things stable
    * Hook component pattern has been used by @nasser and @selfsame and works very well.

# Feature Roadmap

## System Design

@nasser

* core namespace and data design
* spline algorithm and API 
  * defined by control point vec ```[v1 v2 v3 v4]```
  * relative offsets?
  * do we have a normal channel? ```[[v1 n1] [v2 v2]]```
* generation fn specs and registration 
* instancing the generated world along a moving path at 60 FPS
  * KD/Octree?

## Art Direction

@selfsame

[Visual Design Doc](https://github.com/selfsame/procadia/wiki/VR-Infinite-Roller-Coaster)

## Biome Generation Toolkit

@timsgardner

The biome generation is still TBD, but a set of tools can be worked on ahead of time

* tools for placing/generating meshes that don't intersect with track spline
  * seeded perlin layers 
  * Octree/BSP?
* a tag vocabulary for primitives (:cliff :column :tunnel)

### Coaster Physics

* model the velocity of a train on a track
* scrubs the focal point of the infinite world
* global access to velocity for other features
* update the train cars sitting on the spline

## NPCs

@selfsame

* generated NPCs that react to the ride.
* look like tourist at a theme park
* physical reaction to G forces
* emotional reaction to an infinite ride.
  * main source of humor in game
  * communicate terror to human player


## Vomit particle emission

@mysterysal

* fake fluid gfx with chunks
* look into stencil textures (staining shirts)

## Environmental Sound

* use train velocity to generate appropriate sounds
  * audio emitters for each car section
  * Doppler effects
  * wind/ambient layer
* screams
