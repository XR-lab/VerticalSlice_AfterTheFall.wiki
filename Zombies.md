Hier volgt de documentatie voor zombies.

# Spawn System

> Functioneel ontwerp

#### BP_SpawnSystem loops through the waves that are in an array. Then it decides if the game mode is infinite or not and applies that. Then it retrieves the most interesting spawn point in the game depending on their weight. The weight is calculated in the spawn points themselves. When the most interesting spawn point is chosen, the zombies will spawn at that spawn point.

> Technisch ontwerp

#### 
