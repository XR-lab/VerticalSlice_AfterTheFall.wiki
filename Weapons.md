Hier volgt de documentatie voor weapons.

# Pistol
## Shoot mechanic
## Functioneel ontwerp

When the player is shooting there is a dot drawn at the spot where the bullet will hit aka the ray cast. When the bumper trigger is pressed there is haptic feedback given back in the controller to the player that they shot a bullet. This takes ammo away from you magazine inside of the gun. If your magazine is empty then the player can't shoot anymore.

### Technisch ontwerp

When the bumper trigger is pressed the Shoot Raycast, Play Haptic Effect and muzzle fire particle are called upon. This makes it possible to shoot a straight raycast line from the muzzle location until it hits a collider. While also giving back haptic feedback and the muzzle fire particle effect to give the feeling and impression like your firing a real gun.

![Flow chart Gun](https://user-images.githubusercontent.com/78420365/205908401-fa43a2ce-19aa-4b77-b5b1-90d3b6a4a525.png)

## Reload mechanic 
### Functioneel ontwerp 

When the player shoots with the pistols he can shoot x amount of times depending on the magazine size. When the magazine is empty the player can eject it so that he can put in a new magazine with ammo.

### Technisch ontwerp

When player is shooting with the guns the ammo becomes emptier every time the player shoots.
When player shoots it checks for the ammo amount currently in the magazine and decreases it when player shoots.

![Decrease ammo magazine](https://user-images.githubusercontent.com/78420365/213669225-e62f1a61-9876-4cc5-908a-95bff3f2a04a.jpg)

The player can eject the magazine if its empty or not with the A button.
When the player ejects the magazine it is thrown out of the magazine spot with activating physics and collision.
The magazine that is ejected can't be picked up anymore. And the collision box that checks for reloading of the magazine is then activated again.

![Ejecting old empty magazine](https://user-images.githubusercontent.com/78420365/213670614-e23ee45c-206c-43c6-8791-cff34b16ef6f.jpg)

When player picks up new magazine and tries to reload gun by bringing the new magazine to the magazine spot. The collision box checks for a beginning overlap with the current object which is the magazine. When it has a overlap the old magazine will be deleted out of your hand with a destroy actor function and a new magazine will be spawned into the magazine location with a spawn actor function on the gun. at the end of the cycle when the new magazine is put into the magazine spot the collision of the collision box is turned off.

![spawn new magazine into magazine spot](https://user-images.githubusercontent.com/78420365/213674087-ec03b3d8-d990-4b6f-b575-27aa3d54432c.jpg)

![reloading with check collision](https://user-images.githubusercontent.com/78420365/213674149-cf5fb302-8e57-4620-b473-535df8dabbe5.jpg)

## Reload Sound Effect

### Functional Design

The audio reload system is needed for the gun to immerse the player more into the world and create the illusion that he/she is actually handling an actual gun. This functionality allows for unique sounds to be heard when the player is reloading and thereby advances through the stages of the reload process.

### Technical Design

#### Play Reload Sound
The `Play Reload Sound` function has 1 integer parameter, called `Reload Stage`, that is converted from an enum to an integer.

![afbeelding](https://user-images.githubusercontent.com/78432932/208393689-44defd0f-559d-4d5e-bd6c-9d64affad301.png)

This staging system is used so that the MetaSound file knows what sound to play from a given sound effects array.

![afbeelding](https://user-images.githubusercontent.com/78432932/208439994-cc94732b-9861-46ff-9eb3-7a53bbd10fb1.png)
![afbeelding](https://user-images.githubusercontent.com/78432932/208394010-4647f405-c9d2-4400-a3cf-4cf6e0de87ea.png)

The developer only needs to set the `ReloadStage` enum for every possible action described in each state and the sound will be played accordingly.

![afbeelding](https://user-images.githubusercontent.com/78432932/208390558-5346fdb3-ee80-47a3-838c-3f3d36230f8f.png)

# Grenade
## Grenade Detonation Sound Effect

### Functional Design

The grenade detonation sound effect is needed to warn the player that this item is activated and is going to explode.

### Technical Design

The `BP_GrenadeSFX_Component` & `MS_GrenadeSound` need to be applied to the object you are considering a grenade

![afbeelding](https://user-images.githubusercontent.com/78432932/211514716-f7bedd0a-25ee-4982-9a91-35783ad7ef99.png)

### Setup Event

The "Setup Event" is a function that needs to be called, for only 1 tick, as this will apply the given settings to your grenade. Before the detonation sound effect begins playing.

![afbeelding](https://user-images.githubusercontent.com/78432932/211565439-e7c7b82e-b41f-4e4c-a7a1-9ac718436f3e.png)

This function has 5 parameters;
- `Activate Grenade : boolean` = Used to set the state of the grenade, if this is true the grenade will go off 
- `Total Beeps Before Detonation : integer` = Used to set the amount of beeps the player will hear before the accelerated beeping sound effect is heard
- `Delay Between Beep : float` =  Is the time between 2 beeps, this is based on seconds
- `Detonation Delay Degrade Rate : float` = Used as a way to subtract a fixed amount of time from the delay, this is used to give the beeping an accelerating sound effect. 1.0 = No time is lost between each beep --> 0.0 = All time is lost between each beep.
- `Meta Sound Source : Audio Parameter Controller Interface Interface` = Used to call the `MS_GrenadeSound` component so that a sound can be heard upon interaction with the grenade

## Play Grenade Detonation

The 'Play Grenade Detonation' is a function that needs to be called every frame as this will perform the detonation sound effect over time.
!DO NOTE: This function will only work if you've previously set the values of `Setup Event`!

![afbeelding](https://user-images.githubusercontent.com/78432932/211571034-db42c938-bc98-4541-8ef4-966744233a59.png)

This function has only 1 parameter;
- `Delta Seconds : float` = Used to keep track of the delta seconds, this value is then used to for calculating when using time. 

This function also has only 1 output parameter;
- `Exploded : boolean` = Outputs a true if the detonation event has been completed




