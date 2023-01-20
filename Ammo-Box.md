Hier volgt de documentatie voor de ammo box.

# *Ammo box mechanic*
> *Functioneel ontwerp*

When the player shoots on the lock or hits the lock with the gun, the ammo box wil open. If the ammo box is open 2 magazines will spawn and the player can grab them. After a x amount of time the ammo box will close and the player can open it again.  

> *Technisch ontwerp* 

If the player shoots on the ammo box, the box will calculate if the shot is in range of the lock collider. If the shot is in range of collider, then the ammo box will open.

*(Foto van de code van het de calculatie voor als je op de kist schiet)*

When the box is open 2 magazines are spawned. They get spawned at the `FirstMagazine` and `SecondMagazine` location and the magazines get set on those veriables. It also sets the `AmmoBoxMagazine` true on both of the magazines. It also starts a 

*(Foto van de code van het inspawnen van de magazines)* 

If the player picks up a magazine, the `AmmoBoxMagazine` will be set on false on that magazine.

After

