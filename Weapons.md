Hier volgt de documentatie voor weapons.

# *Shoot mechanic*
> *Functioneel ontwerp*

When the player is shooting there is a dot drawn at the spot where the bullet will hit aka the ray cast. When the bumper trigger is pressed there is haptic feedback given back in the controller to the player that they shot a bullet. This takes ammo away from you magazine inside of the gun. If your magazine is empty then the player can't shoot anymore.

> *Technisch ontwerp*

When the bumper trigger is pressed the Shoot Raycast, Play Haptic Effect and muzzle fire particle are called upon. This makes it possible to shoot a straight raycast line from the muzzle location until it hits a collider. While also giving back haptic feedback and the muzzle fire particle effect to give the feeling and impression like your firing a real gun.

![Flow chart Gun](https://user-images.githubusercontent.com/78420365/205908401-fa43a2ce-19aa-4b77-b5b1-90d3b6a4a525.png)

# *Reload mechanic*
> *Functioneel ontwerp*

> *Technisch ontwerp*

# *Steady aim mechanic*
> *Functioneel ontwerp*

> *Technisch ontwerp*

# *Reload Sound Effect*

> *Functional Design*

The audio reload system is needed for the gun to immerse the player more into the world and create the illusion that he/she is actually handling an actual gun. This functionality allows for unique sounds to be heard when the player is reloading and thereby advances through the stages of the reload process.

> *Technical Design*

### Play Reload Sound
The `Play Reload Sound` function has 1 integer parameter, called `Reload Stage`, that is converted from an enum to an integer.

![afbeelding](https://user-images.githubusercontent.com/78432932/208393689-44defd0f-559d-4d5e-bd6c-9d64affad301.png)

This staging system is used so that the MetaSound file knows what sound to play from a given sound effects array.

![afbeelding](https://user-images.githubusercontent.com/78432932/208439994-cc94732b-9861-46ff-9eb3-7a53bbd10fb1.png)
![afbeelding](https://user-images.githubusercontent.com/78432932/208394010-4647f405-c9d2-4400-a3cf-4cf6e0de87ea.png)

The developer only needs to set the `ReloadStage` enum for every possible action described in each state and the sound will be played accordingly.

![afbeelding](https://user-images.githubusercontent.com/78432932/208390558-5346fdb3-ee80-47a3-838c-3f3d36230f8f.png)
