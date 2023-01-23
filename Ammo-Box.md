# *Ammo box mechanic*
## *Functioneel ontwerp*

When the player shoots on the lock or hits the lock with the gun, the ammo box will open. If the ammo box is open 2 magazines will be spawned and the player can grab them. After a x amount of time the ammo box will close and the player can open it again.  

## *Technisch ontwerp* 

If the player shoots on the ammo box, the box will calculate if the shot is in range of the `lock collider`. The box is one mesh thats so we use a sphere collider on the lock. If the shot is in range of sphere collider, the ammo box will open and The `lock collider` collision will be turned off. The box also open if the player overlap the gun with the `lock collider`.

![CalculateShootPoint](https://user-images.githubusercontent.com/90682539/214012107-ec6a7670-5d56-406b-bf68-7a5e516966e4.png)

![OpenAmmoBoxWithGun](https://user-images.githubusercontent.com/90682539/214013083-a4c613bc-be86-4825-8170-ca52e5ff328f.png)

When the box is opened 2 magazines are spawned. They are spawned at the `FirstMagazine` and `SecondMagazine` location and the magazines get set on those variables. It also sets the `AmmoBoxMagazine` true on both of the magazines. After that, a `Delay` wil start.

![BoxOpen](https://user-images.githubusercontent.com/90682539/214013767-8c1ee1ee-d443-412b-aaef-24a3df9039b3.png)

If the player picks up a magazine, the `AmmoBoxMagazine` will be set on false on that BP_Magazine.

![PickUpMagazine](https://user-images.githubusercontent.com/90682539/214014328-9b571ae7-b0ac-44dc-8f04-81696e038afb.png)

After the delay ended the box checks on each of the magazines if `AmmoBoxMagazine` is true or false. If it is true the magazine will be destroyed, but is it false the magazine will not be destroyed. After the check the ammo box will close and the collision on the `lock collider` will be turned on again.

![BoxClose](https://user-images.githubusercontent.com/90682539/214014619-b803c873-494a-4139-a39d-79a4ece6bf93.png)

