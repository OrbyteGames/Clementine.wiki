
* [Movement](https://github.com/OrbyteGames/Clementine/wiki/Clementine#movement)
* [Light Pulse](https://github.com/OrbyteGames/Clementine/wiki/Clementine#use-light-pulse-a-buttton)
* [Light Footprints](https://github.com/OrbyteGames/Clementine/wiki/Clementine#light-footprints)
* [Animations List](https://github.com/OrbyteGames/Clementine/wiki/Clementine#animations-list)

***


### Movement

* Camera relative controls. The current camera's local axis manage Clementine's direction (ref:[Mario64](https://www.youtube.com/watch?v=qINyrjOrAP4))
* Run Speed = 3 (provisional)
* Gravity = 5 (provisional)

![](https://image.ibb.co/d1UmYS/Capsule.jpg)

***

### Use Light Pulse (A buttton)
Player can press A button to emit a light pulse. 
* The Light Pulse has inner cooldown of 0.2s
* The light intense normal state is 0
* A pulse rise it 25 
* Falls slowly over time
* A pulse within a light On Object has a 20% chance to make it explode (range 4m)
* A 100% pulse within a light On Object make it explode (range 4m)
* A pulse turns On Light Off Objects for 6 sec (range 4m)
* A pulse turns On Toys (robot and more) for 1.5 sec (range 1m)
* A 100% intense pulse turns On Puzzle Spotlights(range 1m)
* If reached 100% Light intense it remains at 100% for 1 sec. Then Clementine enters Exhausted state
* While Exhausted light falls slowly and player cannot use Pulse untill 0 is reached
* Trying to Pulse while exhausted triggers an "error" sound
* During Exhausted Clementine speed is reduced by 50%
* Set attributes for all

![](https://image.ibb.co/dg6K9H/Light_Pulse.jpg)

### Light Pulse Workflow

![](https://image.ibb.co/jzeKty/Pulse_Alert.jpg) 

![](https://image.ibb.co/dAtOLd/Pulse_Light_SM.jpg)

***

### Lights within Light Pulse Range

* When a Light On object is within 4m range it enters in Flickering State
* When a Light Off object is within 4m range it enters in Flickering State
* When a Puzzle Spotlight is within 1m range it enters in Flickering State
* When a Toy is within 1m range it enters in Flickering State

### Flickering State
* The lights and Emmisive materials flickers randomly 
* Its flickers the first 0.5 sec
* After the 0.5 sec it flickers randomly 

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
* Walk Exhausted **(NEW)**
* Idle Exhausted **(NEW)**
* Run
* To Stop (between Run and Idle)
* Light Pulse **(NEW)**
* Climb **(REMOVED)**
* Crouch (to cat)
* Happy (puzzle solved)
* Fall 
* Landing
* Sad (End Game(finds her body))

## References

**Crouch**
![Crouch](https://images.fineartamerica.com/images-medium-large-5/girl-and-a-cat-anastasiya-malakhova.jpg)

**Idle**

![Idle](https://thumbs.dreamstime.com/thumb_2022/20228698.jpg)

**Light Pulse**
![Light Pulse](https://i.ytimg.com/vi/IJ171CdINl8/maxresdefault.jpg)



