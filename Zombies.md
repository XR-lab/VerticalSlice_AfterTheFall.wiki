Hier volgt de documentatie voor zombies.

# Spawn System

> Functioneel ontwerp

The Spawn System loops through the waves that are in an array. Then it decides if the game mode is infinite or not and applies that. Then it retrieves the most interesting spawn point in the game depending on their weight. The weight is calculated in the spawn points themselves. When the most interesting spawn point is chosen, the zombies will spawn at that spawn point.

> Technisch ontwerp

In BP_SpawnSystem you can customize the waves. The length of the array determines the amount of waves. In a seperate wave you can edit the wave properties, such as the amount of zombies to spawn in that wave, the delay between the spawning zombies and the delay until the next wave starts.
Below that is a boolean that decides whether the game mode is infinite or not. If it is infinite, the last wave will be repeated.

![Editable variables in BP_SpawnSystem](https://user-images.githubusercontent.com/90683368/212915785-28d4ec3f-ce3a-4e7c-aa51-2ffca3726ac8.PNG)

![Infinite game mode flowchart](https://user-images.githubusercontent.com/90683368/212917998-7c5c51a9-88a4-4cc8-b229-83f46f079d22.PNG)
![Finite game mode flowchart](https://user-images.githubusercontent.com/90683368/212918449-b6bcf506-60ee-4599-b4ea-9fdd8312bc28.PNG)