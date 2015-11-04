_walking simulator_

A first person character controller goes into portals that lead to generated worlds

## pros

* easy for collaborators to jump in and make part of the game
  * could split it up like Jodorowsky's Dune, where each artist got a planet/faction
    ![](http://cdn.thedailybeast.com/content/dailybeast/articles/2014/03/19/jodorowsky-s-dune-and-the-allure-of-the-unmade-masterpiece/jcr:content/image.crop.800.500.jpg/46507411.cached.jpg)
* low committal threshold - no big features need to be in place
  * don't need to worry about game mechanics etc
* clojure powered landscapes
  * can have lots of fun just mushing cubes around
    ![](https://pbs.twimg.com/media/CS7a439XIAAWdbQ.png)
    (made in Arcadia)
      * also get colliders for free when using cubes/cube-based meshes

## cons

* doesn't require a ton of collaboration

## questions

* deterministic/seed-based generation or (rand)?
  * deterministic/seed-based cooler
    ![](http://i.imgur.com/rB3G3zU.png)
    * we would just need ```seeded``` versions of ```rand```, ```rand-int``` and ```rand-nth```, no?
  * rand easier

## references

* [No Man's Sky GDC talk](https://www.youtube.com/watch?v=qcS_Odn7JFM)
  * minimum threshold of coolness below which the project fails and we all have to stop programming and start Learning2Live
* http://panoramic.al/
* https://twitter.com/timsgardner/status/596151752539435008



