
* [Movement](https://github.com/OrbyteGames/Clementine/wiki/Clementine#movement)
* [Climb](https://github.com/OrbyteGames/Clementine/wiki/Clementine#climb)
* [Sphere Collider](https://github.com/OrbyteGames/Clementine/wiki/Clementine#sphere-colliders)
* [Hit Status](https://github.com/OrbyteGames/Clementine/wiki/Clementine#hit-status)
* [Light Footprints](https://github.com/OrbyteGames/Clementine/wiki/Clementine#light-footprints)

***


### Movement

* Camera relative controls. The current camera's local axis manage Clementine's direction (Ref:[Mario64](https://www.youtube.com/watch?v=qINyrjOrAP4))
* Run Speed = 3 (provisional)
* Gravity = 5 (provisional)

![](https://image.ibb.co/d1UmYS/Capsule.jpg)

***

### Climb
The player can climb 1 m heights. It must be 1x1 m up for animation (ref:[Prince of Persia](https://www.youtube.com/watch?v=UgKP0kYnGmU)) 

![](https://image.ibb.co/nFbKL7/Climbing.jpg)

![](https://image.ibb.co/ef6Tf7/Climbing_Colliders.jpg)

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

### Light Footprints

* Clementine leaves light footprints behind her. Remains 3 sec each
* While in Hit Status leaves irregular white spots

![](https://image.ibb.co/hd4shn/Footprints_B.jpg)

***





