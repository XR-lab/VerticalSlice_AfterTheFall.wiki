### Hier volgt de documentation van de Wrist Slot System.

# Functional Ontwerp
The Wrist Slot System zorgt ervoor that you can put voorwerpen in je pols. When je hold een object naast your andere hand, en je released the object, word het in je pols geplaced. Voordat je het released, krijg je ook een vibration dat indicate that it's dichtbij genoeg.

# Technisch Design
There've been added 4 additional functions, "TakeWithLeft", "TakeWithRight", "PutWithLeft", "PutWithRight".  
In the standard EVENT GRAPH, in the EVENT "EnhancedInputAction IA_Grab_Left", a node had been added to the "Started" trigger, calling "TakeWithLeft". And after releasing, "PutWithLeft" is called.  
In the standard EVENT GRAPH, in the EVENT "EnhancedInputAction IA_Grab_Right", a node had been added to the "Started" trigger, calling "TakeWithRight". And after releasing, "PutWithRight" is called.  
The function "GetGrabComponentNearMotionController" has been modified, so that items that are currently being stored in either of the hands, are ignored, and excluded out of the foreach loop. Thus they cannot be picked up by the same hand they're stored in.
