
* [Movement](https://github.com/OrbyteGames/Clementine/wiki/Clementine#movement)
* [Action Button](https://github.com/OrbyteGames/Clementine/wiki/Clementine#action-button)
* [Sphere Collider](https://github.com/OrbyteGames/Clementine/wiki/Clementine#sphere-colliders)
* [Hit Status](https://github.com/OrbyteGames/Clementine/wiki/Clementine#hit-status)
* [Light Footprints](https://github.com/OrbyteGames/Clementine/wiki/Clementine#light-footprints)
* Halo fragments
* Death(Only BossFight)


***


### Movement

* Camera relative controls. The current camera's local axis manage Clementine's direction (Ref:[Mario64](https://www.youtube.com/watch?v=qINyrjOrAP4))
* Run Speed = 3 (provisional)
* Gravity = 5 (provisional)

![](https://image.ibb.co/d1UmYS/Capsule.jpg)

***

### Action Button

Only one button can be pressed in the game. It performs an action depending on where Clementine is located and facing.
* **Push:** The player can push some objects to solve puzzles. These objects can be pushed in 1, 2, 3 or 4 directions. Clementine's run speed is reduced to 1.5 while pushing (1 during hit status) (Ref:[Resident Evil HD](https://www.youtube.com/watch?v=BUeFdVYZyMc))

![](https://image.ibb.co/nMRVSn/Push.jpg)

* **Climb:** The player can climb 1 m heights. It must be 1x1 m up for animation (ref:[Prince of Persia](https://www.youtube.com/watch?v=UgKP0kYnGmU)) 

![](https://image.ibb.co/nFbKL7/Climbing.jpg)

![](https://image.ibb.co/ef6Tf7/Climbing_Colliders.jpg)

**Objects are climbeable or pusheable, NOT both**

***
### Sphere Colliders

Activation Sphere Collider

* Triggers Puzzle Spotlights after 3 sec overlapping (provisional)
* The light value goes from 0 to 100 over 3 sec (provisional)
* If not reached 3 sec it falls slowly to 0 (provisional)
* If reached 3 sec the value (100) remains forever and the puzzle can be solved
* Also gathers collectable items (coins)

FX Sphere Collider (ref: [Castelvania4 42:35](https://www.youtube.com/watch?v=Myn_YNHHvaE))

* Any light off overlapped flickers 1 sec. After that, if still overlapping, it turns on
* Any light on overlapped flickers 1 sec. After that, if still overlapping, it flickers randomly less often (between 2-5 sec)
* Any electronic gadget overlapped flickers 1 sec. After that, if still overlapping, begins animation and sound 

![](https://image.ibb.co/jzCqtS/Sphere_Colliders.jpg)

***

### Hit Status

* Being Hit makes Clementine flickering and reduces her run speed to 2 for 4 sec (provisional)
* A second Hit reduces run speed to 1.5 and resets the duration (4 sec) (provisional)
* Any more Hit = Second Hit 
* Falling from high = Second hit
* **While in Hit status Sphere Colliders are disabled**

![](https://image.ibb.co/ks6QtS/Hit.jpg)

***

### Light Footprints

* Clementine leaves light footprints behind her. Remains 3 sec each
* While in Hit Status leaves a blood trail form light footprints

![](https://image.ibb.co/mnf1YS/Footprints.jpg)

***

### Halo fragments

***

### Death(Only BossFight)


