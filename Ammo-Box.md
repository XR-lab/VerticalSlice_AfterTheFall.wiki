Hier volgt de documentatie voor de ammo box.

# *Ammo box mechanic*
> *Functioneel ontwerp*

When the player shoots on the lock or hits the lock with the gun, the ammo box will open. If the ammo box is open 2 magazines will spawn and the player can grab them. After a x amount of time the ammo box will close and the player can open it again.  

> *Technisch ontwerp* 

If the player shoots on the ammo box, the box will calculate if the shot is in range of the `lock collider`. If the shot is in range of collider, then the ammo box will open and The `lock collider` collision will be turned off. The box also open if the player overlap the gun with the `lock collider`.

*(Foto van de code van het de calculatie voor als je op de kist schiet)*

When the box is opened 2 magazines are spawned. They are spawned at the `FirstMagazine` and `SecondMagazine` location and the magazines get set on those variables. It also sets the `AmmoBoxMagazine` true on both of the magazines. After that, a `Delay` wil start.

*(Foto van de code van het inspawnen van de magazines en van de code waar je ziet wat er gebeurd als de kist open gaat)* 

If the player picks up a magazine, the `AmmoBoxMagazine` will be set on false on that magazine.

*(Foto van de code van wat er gebeurd als je de ammo oppak vanuit de box)*

After the delay ended the box checks on each of the magazines if `AmmoBoxMagazine` is true or false. If it is true on that magazine it will be destroyed, but is it false that magazine will not be destroyed. After the check the ammo box will close and the collision on the `lock collider` will be turned on again.

*(Foto van de code van wat er gebeurd als de delay afgelopen is)*


