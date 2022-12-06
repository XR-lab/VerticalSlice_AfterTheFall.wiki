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
> **Wat moet je doen in unreal engine?**
> ----
> Import je model met de **Rig**, **skeleton**, en **Texture maps**.
> Ga naar de map waar de blueprints van de standard XR-hand models in staan en vervang de model van de engine met die van jou **Zorg wel dat er een rig op die van jou zit voordat je hem vervangt!**
>
>
>> **Wat gebeurt er verder in de engine?**  
> In de `AnimGraph` (In unreal) van de handen kunnen animaties worden aangepast. In de `VRPawn` zijn er events die worden aangeroepen wanneer je verschillende dingen doet met je handen/controllers.
> De handen hebben de 5 animaties nodig, Die gehaltes hebben die door de controller worden aangepast, Zodat het uitgerekent kan worden welke positie de handen moeten nemen, Wanneer de speler een actie uitvoert.


