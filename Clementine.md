
* [Movement](https://github.com/OrbyteGames/Clementine/wiki/Clementine#movement)
* [Climb](https://github.com/OrbyteGames/Clementine/wiki/Clementine#climb)
* [Sphere Collider](https://github.com/OrbyteGames/Clementine/wiki/Clementine#sphere-colliders)
* [Light Footprints](https://github.com/OrbyteGames/Clementine/wiki/Clementine#light-footprints)
* [Animations List](https://github.com/OrbyteGames/Clementine/wiki/Clementine#animations-list)

***


### Movement

* Camera relative controls. The current camera's local axis manage Clementine's direction (ref:[Mario64](https://www.youtube.com/watch?v=qINyrjOrAP4))
* Run Speed = 3 (provisional)
* Gravity = 5 (provisional)

![](https://image.ibb.co/d1UmYS/Capsule.jpg)

***

### Use Inner Power
Player can press A button to emit a light pulse. 
* The light intense normal state is 0
* A pulse rise it 25 
* Falls slowly over time
* A pulse within a light On Object has a 20% chance to make it explode (range 4 meters)
* A pulse turns On Light Off Objects (range 4 meters for lights 1m for toys(robot))
* A 100% intense pulse turns On Puzzle Spotlights(range 1m)
* If reached 100% Light intense it remains at 100% for 1 sec then falls slowly and player cannot use Pulse untill 0 is reached. During this time Clementine speed is reduced by 50%
* Set attributes for all

***

### Climb
The player can climb 1 m heights. It must be 1x1 m up for animation (ref:[Prince of Persia](https://www.youtube.com/watch?v=UgKP0kYnGmU)) 

![](https://image.ibb.co/nFbKL7/Climbing.jpg)

![](https://image.ibb.co/ef6Tf7/Climbing_Colliders.jpg)

***
### Sphere Colliders

Activation Sphere Collider

* Triggers Puzzle Spotlights when contact
* The light value goes from 0 to 100 over 3 sec (provisional)

FX Sphere Collider (ref: [Castelvania4 42:35](https://www.youtube.com/watch?v=Myn_YNHHvaE))

* Any light off contact makes the light flickers 1 sec. After that, it remains on while within the range. when out of range it turns off
* Any light on contact makes the light flickers 1 sec. After that, it remains flickering randomly while within the range less often (between 2-5 sec). It stops flickering when out of range
* Any electric gadget within range turns on light and begins animation and sound. If out of range the process is interrupted 

![](https://image.ibb.co/jzCqtS/Sphere_Colliders.jpg)

***

### Light Footprints

* Clementine leaves light footprints behind her. Remains 1 sec each (provisional)

![](https://image.ibb.co/hd4shn/Footprints_B.jpg)

***
### Animations List

* Wake (intro)
* Idle
* ToWalk (between Idle and Walk)
* Walk
* Run
* To Stop (between Run and Idle)
* Climb 
* Crouch (to cat)
* Happy (puzzle solved)
* Fall 
* Landing
* Sad/Scare/Surprise (End Game(finds her body))

## References

![Crouch](https://images.fineartamerica.com/images-medium-large-5/girl-and-a-cat-anastasiya-malakhova.jpg)

![](https://thumbs.dreamstime.com/thumb_2022/20228698.jpg)





