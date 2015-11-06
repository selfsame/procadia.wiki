1 environment, n repls. Hilarity ensues.
![](http://www.grotesque.com/new_vmm_images/Metaverse2_800pxw.jpg)
It would be pretty easy to support multiple REPLs with their own coordinates into the namespace system and so on. Tricky part would be streaming the game state to multiple frontends, since Unity only allows one active camera to the best of my knowledge.

Could just have a single camera on a single machine that's running the game and the shared monitor, then multiple REPLs, taking data from everyone's laptop as they send commands over (so, laptops would be the equivalent of game controllers). Huge limitation and kind of lame, in light of what we could do if everyone had their own 3D camera, but negates the multiple camera problem. 

Another option is that the only point of synchronization is the scene graph, which gets diffed and updated every frame somehow. So everyone's running their own environment, but other things are coming in over the wire too. Would doubtless lead to lots of weird glitchy state things, but that might be fun too in this context.

May also be able to do a split-screen thing ala the Oculus camera, then just send one half to one person and the other half to the other. Could even rig it up with two monitors on one machine, think Ramsey's done something like this before.

Another way to do it would be to have some _purely_ functional (no rand, for instance) subset of Arcadia that interacts with the environment in a totally locked-down way such that if we stream the sequence of commands to different computers we really do get exactly the same environment on each one.

# pros
* Would be completely awesome
* Actually can't do it in another system
* How do you get more procedural than that
* Been wanting to explore this stuff anyway
* Would force us to beef up the repl
  * including security stuff

# cons
* not sure it's even possible, need to figure out how to transmit game state to multiple unity clients
* users have to be arcadia hackers
  * but that might work for recruitment!
* still need to gamify or funify or something
