Hier volgt de documentatie voor weapons.

# *Shoot mechanic*
> *Functioneel ontwerp*

When the player is shooting there is a dot drawn at the spot where the bullet will hit aka the ray cast. With this there is also a small spread of the bullet so the bullet is not always accurate when shooting. This is to make the game a little bit more difficult for the player. When the bumper trigger is pressed there is haptic feedback given back in the controller to the player that he shot a bullet this takes ammo away from you magazine inside of the gun. If your magazine is empty then the player can't shoot anymore.

> *Technisch ontwerp*

When the bumper trigger is pressed the method shoot is called upon to shoot a raycast from the muzzle location  
  

# *Reload mechanic*

# *Steady aim mechanic*