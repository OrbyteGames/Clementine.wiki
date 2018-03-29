* [Fish Bones](https://github.com/OrbyteGames/Clementine/wiki/Cat#fish-bones)
* [Light charged Cat](https://github.com/OrbyteGames/Clementine/wiki/Cat#light-charged-cat)
* [How it works?](https://github.com/OrbyteGames/Clementine/wiki/Cat#how-it-works)
* [States Machine](https://github.com/OrbyteGames/Clementine/wiki/Cat#cat-states-machine)
* [Animations List](https://github.com/OrbyteGames/Clementine/wiki/Cat#animations-list)

![](https://image.ibb.co/nafFXn/cat.jpg)


***


### Fish Bones
* The cat tries to get some Fish Bones each puzzle (first not)

![](https://image.ibb.co/bwb7Xn/Raspa.jpg)

### Light charged Cat
* Once the cat is fed, he gets a white glow
* The cat puts this white glow in a Torch to turn it on
* The cat loses the white glow and looks for the next puzzle

![](https://image.ibb.co/ebc357/Charged_Cat.jpg)

### How it works?
* His Run speed is higher than Clementine's
* When [FX Sphere Collider](https://github.com/OrbyteGames/Clementine/wiki/Clementine#sphere-colliders) contacts the cat, he runs away
* The cat moves from Stop point to Stop point until a Puzzle point
* In a Puzzle point the cat wants to get the Fish Bones, but needs Clementine to help him solving the puzzle
* When the puzzle is solved, the Cat gets the Fish Bones and becomes [Light Charged](https://github.com/OrbyteGames/Clementine/wiki/Cat#light-charged-cat)
* The Cat thanks Clementine by turning on another [Torch](https://github.com/OrbyteGames/Clementine/wiki/Torches) with a magic howling
* The Cat runs to the next Stop point

***

### How it works?

![](https://image.ibb.co/ndNR57/path.jpg)

* First appears trapped, and Clementine frees him (provisional)

![](https://preview.ibb.co/hvxtk7/Collider1.jpg)

* Runs away from Clementine when she aproaches 

![](https://image.ibb.co/hCAkyS/Collider2.jpg)


***


### Cat States Machine

![](https://image.ibb.co/iESw77/Cat_States_Machine.jpg)


***

### Animations List

* Trapped
* Run
* Idle
* Jump
* Hunger
* Magic (Turn On Torch)
* Smelling

## References

![](https://image.ibb.co/dt2uvS/cat_Samples.jpg)

***


### What if the Clementine doesn't follow the Cat?
* If the distance between Clementine and the Cat is greater than 75m (provisional) the Cat respawns in the nearest **passed** Stop point out of Camera (maybe meows)

### What if all Torches are on?
* When all torches are on, the cat stands in a high place near the stairs staring Clementine and proyecting the death's shadow

