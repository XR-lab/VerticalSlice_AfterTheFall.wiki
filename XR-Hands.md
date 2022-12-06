Hier volgt de documentatie van XR-Hands.
> **wat zijn xr-handen?**
> --------------------------------
>> xr-handen zijn de models die je kunt besturen in vr, ze zijn geconnect aan je controllers,
 zodat je ze net zo kan bewegen en besturen als echte handen.  
>
> **Waar bestaan de XR-Handen uit, En hoe ga je aan de slag?**
> ------------------------------------------------
>> De XR-Handen bestaat uit 2 dingen.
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
> **wat moet je doen in unreal engine?**
> ----
> import je model met de **rig**, **skeleton**, en **texture maps**.
> ga naar de map waar de blueprints van de standard xr-hand models in staan en vervang de model van de engine met die van jou **zorg wel dat er een rig op die van jou zit voordat je hem vervangt!**
> ga naar de project settings en dan naar inputs om 
>
>
>> **wat gebeurt er verder in de engine?**  
> in de `AnimGraph` (in unreal) van de handen kunnen animaties worden aangepast. In de `VRPawn` zijn er events die worden aangeroepen wanneer je verschillende dingen doet met je handen/controllers.
> de handen hebben de 5 animaties nodig, die gehaltes hebben die door de controller worden aangepast, zodat het uitgerekent kan worden welke positie de handen moeten nemen, wanneer de speler een actie uitvoert.


