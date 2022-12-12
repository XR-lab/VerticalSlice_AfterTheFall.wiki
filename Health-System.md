Hier volgt de documentatie van het Health System
  
# Functioneel ontwerp  
The HealthSystem is needed for the zombies and the and other objects that should break after being hit  
for a specific amount of times. It makes it easier for each object to know when they should die/break.  

# Technisch ontwerp
## TakeDamage event  

The TakeDamage event has 1 float input called damage. When TakeDamage is called damage is  
subtracted from the health variable. After that there is a check if health is lower than or equal to 0,  
if so OnDeath will be called on the acor's EventGraph.

## OnDeath event

Each blueprint with a health component can have a different OnDeath event.

## Flowchart

![image](https://user-images.githubusercontent.com/90894914/206859967-abbca361-f222-484b-b267-f184623ab042.png)
