Hier volgt de documentatie voor weapons.

# *Shoot mechanic*
> *Functioneel ontwerp*

When the player is shooting there is a dot drawn at the spot where the bullet will hit aka the ray cast. When the bumper trigger is pressed there is haptic feedback given back in the controller to the player that they shot a bullet. This takes ammo away from you magazine inside of the gun. If your magazine is empty then the player can't shoot anymore.

> *Technisch ontwerp*

When the bumper trigger is pressed. The method ShootRaycast is called upon to shoot a straight raycast line from the muzzle location to the point that it hits a collider. When the bumper trigger is pressed and the player shoots the Play Haptic Effect is also called upon to give the player the feeling he or she is actually firing a gun.  
  
![Gun_Functies_Variabele](https://user-images.githubusercontent.com/78420365/205890890-0c4466e6-bfdc-42e0-a757-3776f2d664fe.png)

# *Reload mechanic*

# *Steady aim mechanic*