# Pickup Objects
## Functioneel ontwerp

When the player is close to an object an indicator appears around the object, it gives a small description of the item. 
When the middle finger button is pressed the object moves quickly to the hand.

you can pickup this item: <br/>
![indacator](https://user-images.githubusercontent.com/91535051/208069282-342c770a-a9d7-4c7f-9a57-a3af8ce6e9ec.png)


you are close enough to pick up this item: <br/>
![indacator2](https://user-images.githubusercontent.com/91535051/208069288-1978992c-3ef3-4769-a61e-3d709d1ece67.png)

you can pick up an item in the vertical slice: </br>
![image](https://user-images.githubusercontent.com/91535051/213674957-89030210-db2a-4fe9-b544-5eff057ee7e2.png)

## Technisch ontwerp

### Find Closest Object Near Raycast
A raycast is casted from each hand and loops trough all the objects found with a grab component in the sphere raycast at the end of the raycast. It disables the physics of the closest object.

### Find Closest Object Within Sphere Trace
The closest object is found and saved in the variable ClosestFoundObject

### Move Object
When the closest object is found its the distance between its position and the position of the hand gets calculated and normlized. After that the object gets pulled to the hand. If the object is close enough it gets grabbed.

### Grab Object
The position of the object is snapped to the position of the hand and the variables HeldComponent Left/Right, PullingObject Left/Right and bIsPulling Left/Right are set null.

### Grabbable Object Trace
At the transform of the closest object an outline is spawned which is destroyed when the raycast is pointed at another object or at nothing.

## Flowchart
a simplified flowchart of how the system works:
![mermaid-diagram-2023-01-20-131453](https://user-images.githubusercontent.com/91535051/213692964-efeaf606-94c1-40e3-a2df-027339eca69d.png)
