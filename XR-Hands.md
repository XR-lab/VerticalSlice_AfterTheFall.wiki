Hier volgt de documentatie van XR-Hands.
> **wat zijn xr-handen?**
> --------------------------------
> **Waar bestaan de XR-Handen uit, En hoe ga je aan de slag?**
> ------------------------------------------------
>> De XR-Handen bestaat uit 3 dingen.
>> - **Een model + Texture maps.**
>>
>> Je hebt een lowpoly mesh (een model met weinig polygonen) gemaakt. vervolgens moet je de highpoly mesh (een model met veel polygonen) van je model gebaked hebben, zodat alle informatie van je highpoly mesh in texturemaps staan. Daarna kan je jou lowpoly mesh met de maps importeren naar Unreal of Unity.
>> **De maps die je nodig hebt zijn je normalmaps en colormaps!**
>>
>>
>> - **Animaties+Skeleton.**
>> We hebben voor de basic XR-handen in totaal 5 animaties met een rig en skeleton nodig en dat zijn:
>> 1. Idle
>> 2. Index curl
>> 3. Point
>> 4. Thumb up
>> 5. Grasp
>
>
>
**(Work in progess)**
> - **Een coding voor alle informatie en acties**
> in de `AnimGraph` (in unreal) van de handen kunnen animaties worden aangepast. In de **VRPawn** zijn er events die worden aangeroepen wanneer je verschillende dingen doet met je handen/controllers.
> 


